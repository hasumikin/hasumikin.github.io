---
layout: default
title: Ruby 4.1に入るStringクラスのビット操作メソッド群
date:   2026-12-21 17:00:00
categories:
---

ばんじまして。[Ruby Advent Calendar 2026](https://qiita.com/advent-calendar/2026/ruby)の21日目の夕方です。

ことしのクリスマス（4日後）にリリースされるRuby 4.1では、Stringクラスにビット操作のメソッド群が入ります。`String#bit_get`や`String#bit_set`など、名前が`bit_`で始まる一連のメソッドです。Rubyコミッタすとうさんの手厚いサポートの下、筆者が提案してマージされました。

この記事では、まずメソッドを簡単に紹介します。そのあと、これらのメソッドでメモリアロケータとファイルシステムをつくってみます。どちらも実用品ではありません。低レイヤな概念をRubyで書けるよ、というデモです。

## Stringはビット列でもある

RubyのStringは、文字列であると同時に*ただのバイト列*です。意外と、ほかの言語はそうじゃないのです。`getbyte`や`setbyte`を使えば、1バイト単位で読み書きできます。しかし、1ビット単位で読み書きするための専用メソッドは、これまでありませんでした。

たとえば、ビットマップの`i`ビット目を1にするナイーブな書き方は、こうです:

```ruby
bitmap.setbyte(i / 8, bitmap.getbyte(i / 8) | (1 << (i % 8)))
```

Ruby 4.1以降では、こう書けます:

```ruby
bitmap.bit_set(i)
```

## メソッドの一覧

追加されたメソッドは次のとおりです。

| メソッド | はたらき |
|---|---|
| `bit_get(offset)` | ビットを`0`か`1`で返す |
| `bit_set?(offset)` | ビットが1なら`true`を返す |
| `bit_set(offset)` | ビットを1にする |
| `bit_clear(offset)` | ビットを0にする |
| `bit_flip(offset)` | ビットを反転する |
| `bit_put(offset, value)` | ビットに`value`を書き込む |
| `bit_count` | 1のビットを数える |
| `bit_index(bit, offset)` | 値が`bit`である最初のビットの位置を返す |

動かすとこうなります。

```ruby
s = "\0".b * 2
s.bit_set(3)      # => "\b\x00"
s.bit_set?(3)     # => true
s.bit_get(3)      # => 1
s.bit_set?(100)   # => nil
s.bit_clear(3)    # => "\x00\x00"
s.bit_flip(0, 4)  # => "\x0F\x00"
s.bit_count       # => 4
s.bit_index(0)    # => 4
```

`bit_set`、`bit_clear`、`bit_flip`、`bit_put`は、レシーバを直接書き換えます。

`bit_set?`以外のメソッドは、`offset, length`またはRangeで範囲も受け取ります。上の例の`bit_flip(0, 4)`は、0ビット目からの4ビットを反転しています。

範囲を指定した`bit_get`と`bit_put`は、そのビット列を1つの整数として読み書きします。`Integer#[]`が整数のビットを範囲で切り出すのと同じ考え方です。

```ruby
s = "\0".b * 2
s.bit_put(8, 8, 0xAB)  # => "\x00\xAB"
s.bit_get(8, 8)        # => 171
s.bit_put(4, 10, 1000) # 10-bit field that straddles a byte boundary
s.bit_get(4, 10)       # => 1000
```

ビットの番号は、デフォルトでは各バイトの最下位ビットから数えます。最上位ビットから数えたいときは`lsb_first: false`を渡します。ネットワークプロトコルのヘッダは、たいてい最上位ビットから数える形式で書かれています。

```ruby
"\x80".bit_get(0)                   # => 0
"\x80".bit_get(0, lsb_first: false) # => 1
```

このメソッド群のポイントは範囲指定ができることです。言い換えると、単一のビットを操作できるだけじゃなく、バイト境界にまたがったデータを一度に操作できます。ナイーブな書き方よりも速度やメモリ効率が向上する点も推しです。

ほかに、String全体をビット演算する`bitwise_not`、`bitwise_and`、`bitwise_or`、`bitwise_xor`（それぞれ`!`版もあります）もあります。

## 例1：メモリアロケータ

ではでは、`malloc`と`free`っぽいものをRuby 4.1で書いてみましょう。

メモリは1024バイトのStringとします。これを16バイトのブロック64個に分けて管理します。管理には2つのビットマップを使います。

- **used**：ブロックが使用中なら1
- **head**：そのブロックから割り当てが始まるなら1

64ブロックなので、ビットマップはそれぞれ8バイトのStringで足ります。

```ruby
class Heap
  BLOCK_SIZE = 16
  BLOCKS = 64

  def initialize
    @memory = "\0".b * (BLOCK_SIZE * BLOCKS)
    @used = "\0".b * (BLOCKS / 8)  # 1 = the block is in use
    @head = "\0".b * (BLOCKS / 8)  # 1 = an allocation starts here
  end

  def alloc(size)
    n = (size + BLOCK_SIZE - 1) / BLOCK_SIZE
    pos = 0
    while (pos = @used.bit_index(0, pos))
      return nil if BLOCKS < pos + n
      busy = @used.bit_index(1, pos, n)
      if busy.nil?
        @used.bit_set(pos, n)
        @head.bit_set(pos)
        return pos * BLOCK_SIZE
      end
      pos = busy + 1
    end
    nil
  end

  def free(ptr)
    pos = ptr / BLOCK_SIZE
    raise ArgumentError, "not allocated: #{ptr}" unless @head.bit_set?(pos)
    @head.bit_clear(pos)
    last = [
      @used.bit_index(0, pos),
      @head.bit_index(1, pos),
      BLOCKS
    ].compact.min
    @used.bit_clear(pos...last)
  end

  def write(ptr, data)
    @memory.bytesplice(ptr, data.bytesize, data)
  end

  def read(ptr, size)
    @memory.byteslice(ptr, size)
  end

  def dump
    (0...BLOCKS).map { |i|
      if @head.bit_set?(i) then "#"
      elsif @used.bit_set?(i) then "+"
      else "."
      end
    }.join
  end
end
```

`alloc`は、連続した空きブロックを先頭から探します（first fit）。

1. `@used.bit_index(0, pos)`で、次の空きブロックを見つける
2. `@used.bit_index(1, pos, n)`で、そこから`n`ブロックの中に使用中のブロックがないかを調べる
3. なければ、`bit_set(pos, n)`で`n`ブロックをまとめて使用中にする
4. あれば、その使用中ブロックの次から探しなおす

`free`は、ポインタだけを受け取ります。割り当てのサイズは、headビットマップからわかります。割り当ての終わりは、次の空きブロックか、次の割り当ての先頭のどちらか近いほうです。どちらも`bit_index`で見つかります。

動かしてみます。`dump`は、割り当ての先頭を`#`、使用中のブロックを`+`、空きブロックを`.`で表示します。

```ruby
heap = Heap.new
a = heap.alloc(40)   # => 0
b = heap.alloc(16)   # => 48
c = heap.alloc(100)  # => 64
puts heap.dump
#=> #++##++++++.....................................................

heap.write(b, "Hello, bits!")
heap.read(b, 12)     # => "Hello, bits!"

heap.free(a)
puts heap.dump
#=> ...##++++++.....................................................

d = heap.alloc(20)   # => 0
e = heap.alloc(64)   # => 176
puts heap.dump
#=> #+.##++++++#+++.................................................
```

`a`を解放すると、先頭に3ブロックの穴が空きます。2ブロックの`d`はこの穴に入ります。しかし、4ブロックの`e`は穴の残り1ブロックには入らず、後ろに置かれます。これが**断片化**（fragmentation）です。メモリの空き総量は十分あるのにNoMemoryErrorになることがあるのは、フラグメンテーションが原因です。

## 例2：小さなファイルシステム

お次は、2KiBのStringをディスクに見立てて、ファイルシステムをつくります。UNIXのファイルシステムと同じく、ブロックビットマップ、inodeビットマップ、inodeテーブルを持たせます。

ディスクは32バイトのブロック64個です。レイアウトは次のとおりです。

```
block 0      bitmaps (block bitmap: bits 0..63, inode bitmap: bits 64..71)
block 1..4   inode table (8 inodes x 16 bytes)
block 5..63  file data
```

inodeは16バイト（128ビット）です。ファイル名、サイズ、データブロックへのポインタを詰めて持ちます。

```
bit   0..63    name (8 bytes)
bit  64..73    size (10 bits, up to 1023)
bit  74..109   block pointers (6 bits x 6)
```

サイズは10ビット、ブロック番号は6ビットです。どちらもバイトの境目をまたぎます。範囲を指定した`bit_put`と`bit_get`を使えば、この半端な幅のフィールドをそのまま読み書きできます。

```ruby
class TinyFS
  BLOCK_SIZE = 32
  BLOCKS     = 64             # 2 KiB disk
  INODES     = 8
  INODE_SIZE = 16             # bytes
  INODE_BASE = BLOCK_SIZE     # the inode table starts at block 1
  DATA_START = 5              # blocks 0..4 are metadata
  PTRS       = 6              # direct block pointers in an inode

  # Bit offsets in block 0
  BLOCK_MAP = 0               # 64 bits: block bitmap
  INODE_MAP = 64              #  8 bits: inode bitmap

  # Bit offsets in an inode
  SIZE = 64                   # 10 bits
  PTR  = 74                   #  6 bits x 6

  def self.format
    disk = "\0".b * (BLOCK_SIZE * BLOCKS)
    disk.bit_set(BLOCK_MAP, DATA_START)
    new(disk)
  end

  def initialize(disk)
    @disk = disk
  end

  attr_reader :disk

  def write(name, data)
    blocks = (data.bytesize + BLOCK_SIZE - 1) / BLOCK_SIZE
    raise "too large" if PTRS < blocks
    raise "disk full" if free_blocks < blocks
    ino = @disk.bit_index(0, INODE_MAP, INODES) or raise "no inode"
    ino -= INODE_MAP
    @disk.bit_set(INODE_MAP + ino)
    base = inode_bit(ino)
    @disk.bytesplice(base / 8, 8, name.b.ljust(8, "\0"))
    @disk.bit_put(base + SIZE, 10, data.bytesize)
    blocks.times do |i|
      blk = @disk.bit_index(0, BLOCK_MAP, BLOCKS)
      @disk.bit_set(BLOCK_MAP + blk)
      @disk.bit_put(base + PTR + i * 6, 6, blk)
      chunk = data.byteslice(i * BLOCK_SIZE, BLOCK_SIZE)
      @disk.bytesplice(blk * BLOCK_SIZE, chunk.bytesize, chunk)
    end
  end

  def read(name)
    base = inode_bit(find(name))
    size = @disk.bit_get(base + SIZE, 10)
    data = "".b
    each_block(base, size) do |blk, len|
      data << @disk.byteslice(blk * BLOCK_SIZE, len)
    end
    data
  end

  def delete(name)
    ino = find(name)
    base = inode_bit(ino)
    size = @disk.bit_get(base + SIZE, 10)
    each_block(base, size) { |blk, _| @disk.bit_clear(BLOCK_MAP + blk) }
    @disk.bit_clear(INODE_MAP + ino)
  end

  def ls
    INODES.times.filter_map do |ino|
      next unless @disk.bit_set?(INODE_MAP + ino)
      base = inode_bit(ino)
      [name_of(base), @disk.bit_get(base + SIZE, 10)]
    end
  end

  def free_blocks
    BLOCKS - @disk.bit_count(BLOCK_MAP, BLOCKS)
  end

  private

  def inode_bit(ino)
    (INODE_BASE + ino * INODE_SIZE) * 8
  end

  def name_of(base)
    @disk.byteslice(base / 8, 8).delete("\0")
  end

  def find(name)
    INODES.times.find { |ino|
      @disk.bit_set?(INODE_MAP + ino) && name_of(inode_bit(ino)) == name
    } or raise "no such file: #{name}"
  end

  def each_block(base, size)
    ((size + BLOCK_SIZE - 1) / BLOCK_SIZE).times do |i|
      blk = @disk.bit_get(base + PTR + i * 6, 6)
      len = [size - i * BLOCK_SIZE, BLOCK_SIZE].min
      yield blk, len
    end
  end
end
```

`format`は、メタデータが使う0から4番のブロックを`bit_set(BLOCK_MAP, DATA_START)`で使用中にします。

`bit_index`に範囲を渡すと、その範囲の中だけを探します。返す位置は、String全体の先頭から数えた位置です。そのため、`write`はinodeビットマップの位置`INODE_MAP`を引いてinode番号にしています。

`free_blocks`は、ブロックビットマップの範囲で`bit_count`を呼ぶだけです。`df`コマンドの中身はこれで書けます。

動かしてみます。

```ruby
fs = TinyFS.format
fs.write("hello", "Hello, TinyFS!")
fs.write("poem", "Ruby is a programmer's best friend. " * 3)
fs.ls          # => [["hello", 14], ["poem", 108]]
fs.free_blocks # => 54
puts fs.read("poem")
#=> Ruby is a programmer's best friend. Ruby is a programmer's best friend. Ruby is a programmer's best friend.

fs.delete("hello")
fs.ls          # => [["poem", 108]]
fs.free_blocks # => 55
```

ディスクは1つのStringです。したがって、`File.binwrite`で保存すれば、それがディスクイメージになります。

```ruby
File.binwrite("tiny.img", fs.disk)
fs2 = TinyFS.new(File.binread("tiny.img"))
fs2.ls # => [["poem", 108]]
```

`hexdump -C tiny.img`でイメージを覗くと、0番ブロックのビットマップや、inodeに詰めたファイル名が見えます。

```
00000000  df 03 00 00 00 00 00 00  02 00 00 00 00 00 00 00  |................|
00000010  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000020  68 65 6c 6c 6f 00 00 00  0e 14 00 00 00 00 00 00  |hello...........|
00000030  70 6f 65 6d 00 00 00 00  6c 18 07 92 00 00 00 00  |poem....l.......|
00000040  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
*
000000a0  48 65 6c 6c 6f 2c 20 54  69 6e 79 46 53 21 00 00  |Hello, TinyFS!..|
```

削除したはずの`hello`のinodeと中身が、まだ残っています。`delete`はビットマップのビットを0にするだけで、データは消さないからです。本物のファイルシステムでも、削除したファイルを復元できることがあるのは、これと同じ理由です。

## Spinelで書けば本物になる？

これらの例は"おもちゃ"です。CRubyでは、Stringの1ビットを書き換えるたびにメソッド呼び出しが起きます。アロケータの下にはRuby自身のGCと本物のmallocもいます。

ところで、Spinel[^spinel]はRubyのプログラム全体を型推論して、Cのコードを生成するAOTコンパイラです。Spinelでは、Stringは単なるバイト列のバッファになります。もし`bit_set`や`bit_index`がそれぞれ数命令のビット演算になるなら、話が変わります。

[^spinel]: [https://github.com/matz/spinel](https://github.com/matz/spinel)

そうなれば、Rubyで書いたアロケータやファイルシステムが、Cで書いたものと同じようなコードになるはずです。マイコンのフラッシュを管理するファイルシステムや、組み込み向けのメモリアロケータを、Rubyで書いて実際に使えるかもしれません。そのためには、`bit_slice`や`bit_splice`もほしくなりそうです。来年の課題です。

もちろん、CRubyやPicoRubyにもすでに実用のユースケースがあります。CRubyならApache Arrowのバリディティビットマップ操作、PicoRubyならビットマップのフォントや画像の操作、ハフマン符合やランレングス圧縮などです。みなさんも面白い使いかたを探してみてください。それでは良いお年を！

----
