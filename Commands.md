# Usage
## Directory structures
```
vimTwitter --+-- vim -----+-- autoload ----- twitter.vim
             |            |
             |            +-- syntax ----+-- twitter_user_timeline.vim
             |                           |
             |                           +-- twitter_tweet.vim
             |                           |
             |                           +-- twitter_user.vim
             +-- python --+-- functions.py
                          |
                          +-- *.py
```

## Setup
Suppose that the directory `vimTwitter/python` is located at `~/my/twitter/path/python`.

In your `.vimrc`, set the variable `let g:twitter_script_path = '~/my/twitter/path/python'`, and, for instance:
```
" How many tweets retrieved from
let g:twitter_timeline_count = 30
" Your twitter screen name
let g:twitter_user_name = 'your twitter account'
" Alias
nnoremap <silent><leader>tt :call twitter#print_timeline()<CR>
nnoremap <silent><leader>ts "syiw:call twitter#show_tweet(@s)<CR>
nnoremap <silent><leader>tu "syiw:call twitter#show_user(@s)<CR>
nnoremap <silent><leader>ti :call twitter#list_follows()<CR>
nnoremap <leader>tl "syiw:call twitter#favorite(@s)<CR>
nnoremap <leader>tr "syiw:call twitter#retweet(@s)<CR>
nnoremap <leader>tf :call twitter#follow(@u)<CR>
```

You should get your Consumer Key, Consumer Secret, Access Token and Access Secret beforehand, and set the enviromnent variables such as `TWITTER_CONSUMER_KEY`, which are loaded in python scripts.
