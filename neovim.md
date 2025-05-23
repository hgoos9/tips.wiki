# 참고 
https://velog.io/@mythos/Linux-neovim-%EC%84%A4%EC%A0%95-CoC-Vim-Plug-treesitter-NERDTree

# neovim download

https://github.com/neovim/neovim/blob/master/INSTALL.md

* nvim binary파일을 PATH에 설정.
* nvim을 alias로 vim 으로 설정.


# plugin manager 설치

* vim-plug : https://github.com/junegunn/vim-plug


```
sh -c 'curl -fLo "${XDG_DATA_HOME:-$HOME/.local/share}"/nvim/site/autoload/plug.vim --create-dirs \
       https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim'
```

## lualine plugin 설치 

* https://github.com/nvim-lualine/lualine.nvim

### lualine icon이 깨지지 않기 위해 nerd-fonts를 설치.

* https://github.com/ryanoasis/nerd-fonts/releases

* ubuntumono nerd font 설치
[UbuntuMono.tar.xz](https://github.com/ryanoasis/nerd-fonts/releases/download/v3.3.0/UbuntuMono.tar.xz)

### lualine 에서 searchcount 보여주기

* https://github.com/nvim-lualine/lualine.nvim?tab=readme-ov-file#searchcount-component-options

```
lualine_a = {'mode', { 'searchcount', maxcount = 9999999 } },

```

## treesitter plugin 설치

* https://github.com/nvim-treesitter/nvim-treesitter?tab=readme-ov-file#installation

### language parser 설치.
* https://github.com/nvim-treesitter/nvim-treesitter?tab=readme-ov-file#language-parsers

* https://github.com/nvim-treesitter/nvim-treesitter?tab=readme-ov-file#supported-languages
```
:TSInstall <language_to_install>
```


## coc plugin 설치
[init.vim.txt](https://github.com/user-attachments/files/19550528/init.vim.txt)


* coc : code completion plugin.

* https://github.com/neoclide/coc.nvim

### coc install

* https://github.com/neoclide/coc.nvim/wiki/Install-coc.nvim



### coc language server

https://github.com/neoclide/coc.nvim/wiki/Language-servers

#### example for json and javascript

* You have to install coc extensions or configure language servers for LSP support.

```
:CocInstall coc-json coc-tsserver

```

#### example for c lang

* You have to install coc extensions or configure language servers for LSP support.

```
:CocInstall coc-clangd

```

* ubuntu 에서 clangd 가 설치되어 있어야 함.

```
sudo apt install clangd
```

##### coc-clangd 사용시 특정 경로의 *.h, *.c 파일 추가 방법

* 프로젝트 루트(예: Git 루트)에 .clangd 파일을 만들어서 설정

```
CompileFlags:
  Add: [
    "-I/path/to/your/include",
    "-Ianother/custom/include"
  ]
```
* 파일 경로 예시

```
/your-project/
  .clangd
  src/
  include/
```



#### nvim 상태 체크

```
:checkhealth
```

#### init.vim 및 관련 coc 설정

* https://github.com/neoclide/coc.nvim/wiki/Completion-with-sources

# init.vim

* ~/.config/nvim/init.vim

```
call plug#begin('~/.vim/plugged')
Plug 'nvim-treesitter/nvim-treesitter', {'do': ':TSUpdate'}
Plug 'nvim-lualine/lualine.nvim'
Plug 'nvim-tree/nvim-web-devicons'
Plug 'morhetz/gruvbox'
Plug 'tpope/vim-fugitive'
Plug 'neoclide/coc.nvim', {'branch': 'release'}
call plug#end()

"set runtimepath^=~/.vim runtimepath+=~/.vim/after
"let &packpath = &runtimepath
"source ~/.vimrc


lua << END
require('lualine').setup {
    options = { theme = 'wombat' },
    sections = {
        lualine_a = {'mode', { 'searchcount', maxcount = 9999999 } },
    }
}
END


set nu

"--- if 'set paste' is set, coc is disabled. do not use 'set paste'. -----
"set paste


set mouse=
"set mouse=a

"--- use only space -------"
set tabstop=4
set shiftwidth=4
set expandtab
"--------------------------"

"--- use space for json/javascript/html/python -------"
autocmd BufRead,BufNewFile *.json set filetype=json
autocmd Filetype json setlocal ts=2 sw=2 expandtab
autocmd Filetype javascript setlocal ts=2 sw=2 expandtab
autocmd Filetype html setlocal ts=2 sw=2 expandtab
autocmd Filetype python setlocal ts=2 sw=2 expandtab
"-------------------------------------------------"

"--- set noexpandtab for makefile -------"
autocmd FileType make setlocal noexpandtab
"----------------------------------------"

set hls

colo desert


"---------find(search) ------------------------------------
nmap ,fi /<c-r>=expand("<cword>")<cr><cr>
nmap ,rep :%s/<c-r>=expand("<cword>")<cr>/

"https://stackoverflow.com/questions/15123477/tmux-tabs-with-name-of-file-open-in-vim
if exists('$TMUX')
    autocmd BufEnter * call system("tmux rename-window '" . expand("%:t") . "'")
    autocmd VimLeave * call system("tmux setw automatic-rename")
endif




"---------coc keymap ------------------------------------
" Enter 키로 자동 완성 선택
inoremap <silent><expr> <CR> pumvisible() ? coc#_select_confirm() : "\<CR>"

" Tab으로 자동 완성 목록 탐색
inoremap <silent><expr> <Tab> pumvisible() ? "\<C-n>" : "\<Tab>"
inoremap <silent><expr> <S-Tab> pumvisible() ? "\<C-p>" : "\<S-Tab>"


" go to definition in horizontal split
nnoremap <silent> ,st :sp<CR>:call CocActionAsync('jumpDefinition')<CR>

" go to definition in vertical split
nnoremap <silent> ,vt :vsp<CR>:call CocActionAsync('jumpDefinition')<CR>


" 정의로 이동 (gd)
nmap <silent> gd <Plug>(coc-definition)

" 형식 정의로 이동 (gy)
nmap <silent> gy <Plug>(coc-type-definition)

" 참조 찾기 (gr)
nmap <silent> gr <Plug>(coc-references)

" 변수 이름 변경 (F2)
nmap <silent> <F2> <Plug>(coc-rename)

" 코드 액션 (Shift + Enter)
nmap <silent> <S-CR> <Plug>(coc-codeaction-selected)
vmap <silent> <S-CR> <Plug>(coc-codeaction-selected)

" Hover 문서 보기 (K)
nnoremap <silent> K :call CocActionAsync('doHover')<CR>

" 진단 메시지 이동 ([g, ]g)
nmap <silent> [g <Plug>(coc-diagnostic-prev)
nmap <silent> ]g <Plug>(coc-diagnostic-next)


```

#### coc 유용한 단축키

* 함수이름위에서 대문자(K) 누르면 함수parameter 및 return값에 대한 설명이 Popup됨.


[init.vim.txt](https://github.com/user-attachments/files/19536731/init.vim.txt)