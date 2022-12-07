# Installation

You can simply install this plugin with your favorite plugin manager or even the native plugin manager.

## [Packer.nvim]()

### Stable

```lua
use 'AbdelrahmanDwedar/awesome-nvim-colorshemes'
```

### Develop branch

```lua
use {
  'AbdelrahmanDwedar/awesome-nvim-colorschemes',
  branch = 'develop'
}
```
---

## [vim-plug]()

### Stable

```lua
Plug 'AbdelrahmanDwedar/awesome-nvim-colorschemes'
```

### Develop branch

```lua
Plug 'AbdelrahmanDwedar/awesome-nvim-colorschemes', { branch = "develop" }
```

---

## Native plugin manager

To install a plugin with the native plugin manager of [neovim]() you just need to clone the repository in `~/.local/share/nvim/site/pack/[whatever name you want]/`

You can do that with the following command:

```bash
# you can replace "colorschemes" with whatever you want
git clone https://github.com/AbdelrahmanDwedar/awesome-nvim-colorschemes.git ~/.local/share/nvim/site/pack/colorschemes/
```


And if you want to switch to the develop branch you can do that in the repository after cloning it with the following command:

```bash
git checkout -b develop
```

---

# Setup

You don't need much to set up this plugin, all it does is it will have the colorschemes ready to use.  
At this point, you actually can just you `:colorscheme [some colorscheme]` and go with the defaults.

But if you want to configure the colorscheme of your choice **you go to its documentation and follow how that specific colorscheme is being configured**, and that has nothing to do with our plugin at this point, you'll depend on their amazing work.