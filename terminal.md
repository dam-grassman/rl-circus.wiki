# A bunch of geek terminal command line

### Open File Manager from cmd line

From current location in terminal
``` 
xdg-open . 
```

From absolute path
``` 
xdg-open /path/to/open
```

### Tmux

`Ctrl + B` + desired action :

| Key | Action |
|:---:|:--:|
|c| open new session|
|n| switch to next tab|
|d| quit session|
|"| split window vertically and create new tab|
|%| split window horizontally and create new tab|
|&larr;, &uarr;, &rarr;, &darr;| switch tab |
|[| Scroll Mode (`q` to quit)|
### System info 

RAM, current processes and other info 
``` 
htop 
```

Watch GPU Nvidia info 
``` 
watch -n 1 -d "nvidia-smi"
```

Find out which command the shell executes:
``` 
type -a ls
``` 
