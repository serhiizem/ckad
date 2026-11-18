# Cheatsheet

Fill this in near the end. Only what I want to type from memory in the exam.

## Shell setup

```bash
alias k=kubectl
export do="--dry-run=client -o yaml"   # k run nginx --image=nginx $do > pod.yaml
export now="--force --grace-period=0"  # k delete pod x $now
```

## Imperative generators

```bash
# TODO
```

## Inspect / debug

```bash
# TODO
```

## vim

```vim
" ~/.vimrc
set expandtab tabstop=2 shiftwidth=2
```
