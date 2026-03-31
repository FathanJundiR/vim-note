10

# Keluar
	- Tanpa save = :q
	- save = :wq

# Write (save)
    - :w                => Write (save)
    - :wq               => Write + exit
    - :saveas new.txt   => Tiap write, disimpan ke file baru new.txt

# Delete
	- x   => Huruf di kursor
    - 2x  => Hapus 2 huruf
 	- dw  => Kata
	- d$  => To the end of the line
	- d2w => Hapus sampe awal 2 kata di depan
	- dd  => Whole line
    - J   => Delete line break 

# Insert 
	- i => insert sebelum kursor
    - o => insert ke line baru di bawah kursor
    - O => insert ke line baru di atas kursor 

# Append
	- a => Append setelah kursor
	- A => Append di belakang line

# Motion
	- w => ke huruf awal dari kata berikutnya
	- e => ke huruf akhir dari kata berikutnya
	- $ => ke akhir baris
    - b => ke huruf awal dari kata yang sekarang
    - 0 => Ke awal baris, whitespace termasuk
    - ^ => Ke huruf pertama di baris

# Undo
    Undo untuk ke versi terakhir setelah masuk mode Normal 
	- kek ctrl+z = u || :u = kek ctrl+z
	- dibalikin ke kondisi semula, restore line = U

# Redo
    - ctrl + r => redo

# Put
	- munculin yg barusan di delete = p 
	- kalo delete huruf, p akan naro huruf setelah kursor
	- kalo delete line, p akan naro line dibawah kursor

# Replace
	- r     => replace huruf di kursor. Setelah replace otomatis langsung masuk ke normal mode lagi.
	- R     => sama kek r, tapi terus berlanjut, bisa lebih dari 1 huruf
    - 5rx   => ganti 5 huruf dengan huruf 'x'

# Change
	Akan menghapus dan bisa langsung insert
	WAJIB MOTION
	- ce    => ubah ke akhir huruf
	- cw    => ubah kek ce, ubah 1 kata
	- c2e   => ubah ke akhir 2 huruf 
    - cc    => ubah satu abri

# Pindah Line
    Command yg bisa bikin pindah ke line lain disebut jump. kecuali fx tx h j k l w e $
	- Ctrl + g     => melihat kita di line berapa
	- gg           => ke awal file 
	- G            => ke akhir file 
	- angka -> G   => menuju ke line sesuai angka
    - H            => pindah ke viewport atas
    - M            => pindah ke viewport tengah
    - L            => pindah ke viewport bawah
    - ``           => balik ke line awal sebelum pake G atau gg 
    - Ctrl + O     => undo ke posisi jump sebelumnya
    - Ctrl + I     => redo ke posisi jump berikutnya

# Shortcuts
    some opertator-motion punya shortcut:
    - x <-> dl      => hapus karakter di bawah kursor
    - X <-> dh      => hapus karakter di kiri kursor
    - D <-> d$      => hapus sampai akhir baris
    - C <-> c$      => ubah sampai ke akhir baris
    - s <-> cl      => ubah 1 karakter
    - S <-> cc      => ubah 1 baris

# Pindah ke character
    find bisa digunakan untuk pindah ke karakter yang ada di dalam baris
    - fa => pindah ke huruf 'a' yang ada di sebelah kanan kursor.
    - 3fa => pindah ke huruf 'a' ke-3 yang ada disebelah kanan kursor.
    - Fa => pindah ke huruf 'a' yang ada di sebelah kiri kursor.
    - ta => pindah ke sebelum huruf 'a' yang ada di sebelah kanian kursor.
    - Ta => pindah ke sebelum huruf 'a' yang ada di sebelah kiri kursor.

# Matching bracket [] {} ()
    - %  => Pindah ke matching parenthesis.
    Jika kursor lagi bukan di bracket, kursor akan pindah ke bracket pertama

# Marks
    > Bisa bikin 26 mark local (a-z), dan 26 mark global (A - Z)
    > Mark bakal tetep ada selama mark yang sama belum dibuat lagi
    > Mark local spesifik buat masing-masing file
    - ma        => ngasih mark 'a' ke tempat di bawah kursor
    - `a        => pindah ke mark 'a'
    - 'a        => pindah ke baris mark 'a'
    - :marks    => list marks yg ada
    - `         => posisi kursor sebelum jump
    - "         => posisi kursor 
    - [         => start of the last change
    - ]         => end of the last change

# Scroll
    - ctrl + U => scroll setengah layar ke atas
    - ctrl + D => scroll setengah layar ke bawah
    - ctrl + E => scroll bawah
    - ctrl + Y => scroll atas

# Search 
	- /              => Mencari, forward direction
	- ?              => Mencari, backward direction
	** untuk n dan N harus tekan enter dulu setelah mencari dengan ?  atau / **
	- n              => hasil pencarian selanjutnya [ / bawah-kanan, ? atas-kiri]
	- N              => hasil pencarian selanjutnya, tapi arah berlawanan [ / atas-kiri, ? bawah-kanan]
	- ctrl + o       => balik ke posisi kursor sebelum kita neken / atau ?
    - :set ignorecase => tidak peduli mau upper atau lower case
    - :set noignorecase => case sensitive
    - *                 => taro di atas kata, kata itu akan di-search. 
    - #                 => sama kayak \*, tapi beda arah
    - /the              => cari semua 'the'
    - /the\>            => cari kata yang akhirannya "the"
    - /the\<            => cari kata yang awalannya "the"
    - /\<the\>          => exact "the", "there" "these" ga kepilih

## search pattern
    Vim pakai regex untuk search.
    - /^the             => cari semua 'the' yg ada di awal kalimat
    - /the$             => cari semua 'the' yg ada di akhir kalimat
    - /^the$            => cari baris yg cuman ada kata 'the'
    - /t.e              => cari kata yg awalnya 't' akhirnya 'e'. tree, the, there
    - /ter\.            => cari kata yang ada "ter."

# Match 
	- % => pasangan (), {}, dan [] 

# Subtitute
	- Mengganti kata di baris
	- Conso:
	1) :s/thee/the
		- Mengganti thee dengan the
		- hanya mengganti thee PERTAMA
	
	2) :s/thee/the/g
		- Mengganti thee dengan the
		- Mengganti SEMUA thee YANG ADA DI BARIS TERSEBUT

	3) :1,3s/thee/the/g
		- Mengganti thee dengan the di line 1-3

    4) :5,$s/thee/the/g
        - Mengganti thee dengan the di line 5 sampai akhir file
	
	4) :%s/thee/the/g
		- Mengganti thee dengan the di semua baris
	
	5) :%s/thee/the/gc
		- sama kek nomor 4, bedanya ada prompt buat y or no

    ## Flags:
    - g     => global, mengganti semua kata yang dicari.
    - c     => confirm, prompt yes or no
    - i     => Ignore case-sensitive

# External Command
	- :!external_command = Eksekusi shell command di vim
	- Conso:
		- :!ls
		- :!cd

# Save 
	- :w = save file 
	- :w nama_baru = Kek save as. Buat copyan file yang lagi dibuka dengan nama yang lain. Saat save as ini, vim masih ngebuka file yang lama.
	- Kalau mau buka nama_baru, harus keluar dulu dari vim, trus buka file nama_baru.
	- file nama_baru di save sesuai dengan posisi folder  sebelum eksekusi command buat buka file pake vim. Conso:
		1) Lagi di folder ~. Trus langsung buka file 'nvim Documents/programming/tutor/neovim/shorcut'. 
		   Maka kalo kita save file nama_baru, kesimpennya di ~.
		
		2) Lagi di folder Documents/progrmaming/tutor/neovim. Trus buka file 'nvim shorcut'.
		   Maka file nama_baru kesimpen di Documents/programming/tutor/neovim
			
# Visual Selection
	- v = block baris / kata yang diinginkan
	- setelah itu, pencet : untuk masukkan command, conso:
		- :w nama_baru = untuk ngesave bagian yang diselect ke file nama_baru
		- :d || :x = delete bagian yang diblock

# Retrieve (Mengambil)
	- Bisa mengambil isi sebuah file atau output dari command, lalu dimasukkan ke dalam file yang lagi dibuka.
	- Yang diambil akan dimasukkan ke bawah kursor.
	- :r nama_file = ambil isi nama_file, Conso:
		':r Test'

	- :r !command_shell = ambil output dari command, conso:
		':r !ls'

# Insert Line
	- Nambah line dan langsung masuk ke insert mode di line baru
	- o = nambah lin:e baru di bawah kursor
	- O = nambah line baru di atas kursor
 
# Copy Paste
	- bisa dipaduin dengan motion, visual mode dll
	- y     => copy
	- p     => paste
	- yw    => copy satu Kata

# Help
    - :help E37 => Buka help message E37

# ===== Editing More Than One File =====
# Edit Another File
    - :edit file.txt    => Edit file.txt. Tapi current file harus di save dulu. Klo blum di-save bakal error.
    - :edit! file.txt   => Edit file.txt. Kalau current file belum di-search, discard change

# Edit Multiple Files
    - vim one.c two.    => edit 2 file, yg ditampilin file pertama
    - :next             => Lanjut edit file berikutnya, WAJIB save manual current file
    - :write            => Write (save) file
    - :wnext            => Lanjut edit file berikutnya, auto save current file
    - :next!            => Lanjut edit file berikutnya, perubahan di current file discard
    - :previous         => Lanjut edit file sebelumnya, WAJIB save manual current file
    - :wprevious        => Lanjut edit file sebelumnya, auto save current file
    > next dan previous bisa dipadukan dengan motion seperti :2next
    - :last             => Lanjut edit file terakhir, WAJIB save manual current file
    - :first            => Lanjut edit file pertama, WAJIB save manual current file
    > TIDAK ADA WLAST DAN WFIRST
    - :set autowrite    => Auto save current file
    - :set noautowrite  => Gak auto save current file 
    - :args             => Liat list file yang lagi di-edit. Current file yang diapit brackect \[\]
    
# Editing Another List Of Files
    - :args one.c two.c => Edit file one.c two.c. Jangan lupa :write current file
    - :args! one.c two.c => Discard changes on ccurrent filei
    > Bisa juga pakai wildcard atau regex
    - :args *.txt
    - :arglist-quit     => Berhenti edit batch    

# Jumping File to file
    - ctrl + ^  => Pindah ke alternate (previously edit) file. Tekan lagi balik ke current file.
    > Tidak bekerja kalau masih di file pertama.
    > :next :previous relative berdasarkan current file.

# Predifined Marks
    - `"    => Balik ke posisi terakhir cursor saat meninggalkan file
    - `.    => Balik ke posisi terakhir ngedit

# ===== Backup File =====
    - :set backup           => Bikin backup file "one.txt~"
    - :set backupext=.bak   => Custom name "one.txt.bak"
    - :set writebackup      => Bikin backup, kalau berhasil write makabackup otomatis dihapus
    - :set patchmode=.orig  => Bikin copyan dari original file. Disimpen ga diubah

# ===== Copy Text Between Files =====
    > Copy paste kayak biasa. Buka file pakai :edit

## Register
    > Ini berguna ketika ingin copy banyak tempat sekaligus.
    > Register adalah tempat vim menaruh Text
    > Dari a-z
    - "         => Specify register for some operations
    - "l3yy     => Copy 3 baris dan taruh di register "l"
    - "lp       => Paste register "l"
    - "wdaw     => Delete kata yang ada di register "w"

## Append File
    - :write >> yah.txt => Copy current file, append ke yah.txt

# ===== Viewing File =====
    - nvim -R readme.txt => Read-only mode
    - :w!                => Paksa write pas mode read-only
    - nvim -M readme.txt => Force read-only, ga bisa di write

# ===== Split =====
    - :split        => Split window horizontal
    - :split two.c  => Window baru ngebuka file two.c
    - :vsplit two.c => Window baru ngebuk file two.c secara vertical
    - :3split two.c => Window baru dengan height 3 line ngebuka file two.c

    - :close        => Close window
    - :only         => Close all window kecuali yang lagi dibuka
    - :new          => Buka window di file kosong
    
## Moving Between Windows
    KEY COMBINATION BUAT NVIM, NVCHAD JUGA BISA PAKE
    NVCHAD PUNYA KEY COMBINATIONNYA SENDIRI 
    - ctrl+w+motion(hjkl)   => Pindah window
    - ctrl + w  t           => Pindah ke top window  
    - ctrl + w  b           => Pindah ke bottom window

## Moving Windows
    - ctrl + w MOTION(H,J,K,L)         => Pindahin current window ke ujung sesuai motion dan full width

## Commands for All Windows
    - wall  => Save changes semua window
    - qall  => Quit semua window. Tapi kalo ada unsaved changes, vim ga ketutup dan cursor ke window unsaved changes itu.
    - wqall => Save Quit semua windows.
    - qall! => Discard changes dan quit.

# ===== Diff =====
    Misal kita punya file main.c, kita edit menggunakan vim.
    :edit main.c

    Lalu kita ingin melihat perbedaan sebelum dan sesudah diedit (main.c masih dibuka di vim).
    - horizontal split:
        :diffsplit main.c~
    - vertical split:
        :vertical diffsplit main.c~

PELAJARIN LAGI MODUL 8 WOK, HARUS DICOBAIN INI MAH. LIER ANYNG WKWK
MODUL 9 SKIP

# ===== Making big changes | Mod.10 ======

## Record and Playback Commands
    - qa    => record macro, save ke register 'a'
    - q     => stop record
    - 3@a   => jalanin macro regis:ter 'a' 3 kali
    - @@    => jalanin register yang terakhir dipakai
    
## Editing Register
    - "np   => paste isi register 'n' ke current file
    - "ny$  => copy baris ke register 'n' 

## Append Register
    - qC    => Record macro, append ke register 'c'

## Subtitution
    :[range]subtitute/from/to/[flags]
    from adalah pattern, bisa pakai regex
    - :s/teacher/guru       => Ganti first occurance "teacher" dengan "guru" di current line
    - :%s/teacher/guru      => Ganti first occurance "teacher" dengan "guru" di semua line
    - :%s/teacher/guru/g    => Ganti semua occurance "teacher" dengan "guru" di semua line
    - :%s/teacher/guru/c    => Ganti first occurance "teacher" dengan "guru" di semua line dengan confirmation
        Answers:
            y   => yes
            n   => no
            a   => All; apply ke semua tanpa confirmation lagi
            q   => Quit; Ga jadi
            l   => Last; apply, lalu quit
    - :%/^the/these/        => Ganti semua "the", kalau "the"nya ada di awal baris
    - :s/\/ini/\/awa        => Ganti "/ini" dengan "/ana"

# ===== NVCHAD =====
space => leader key, permulaan dari shortcut
space + c + h => cheatshee
space + r + n => relative line number

## Theme
    - space t h => theme

## Syntax Higlighting
    - :TSInstallInfo        => check syntax Higlighting yang udah diinstal
    - :TSInstall Javascript => install highlighting buat bahasa

## Split
    - :sp                   => horizontal split (split atas bawah)
    - :vsp                  => vertical split (split kanan kiri)
    - ctrl + motion(hjkl)   => move between splits

## File Tree (nvtree)
    - ctrl + n      => open tree file
    - m             => mark file
    - a             => create file
    - c             => copy file
    - p             => paste copied file
    - r             => rename file
    - space + f + f => cari file atau directory
    - space + f + b => cari fiel yang lagi dibuka

## Buffer (tab file)
    - tab           => pindah ke buffer kanan
    - shift + tab   => pindah ke buffer kiri
    - space + x     => close buffer

## Access shell
    - space + h     => horizontal shell (bawah)
    - space + v     => vertical shell (kanan)

## Customize File
directory: `~/.config/nvim/lua`
`chadrc.lua` => customize default config nvchad. Digunakan untuk merubah plugin dan option nvchad.
`options.lua` => customize neovim options and commands. Digunakan untuk merubah settingan neovim.

