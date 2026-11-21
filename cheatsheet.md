# Cheatsheet

[← Back to index](README.md)

Fill this in near the end. Only what I want to type from memory in the exam.

## Shell setup

```bash
alias k=kubectl
export do="--dry-run=client -o yaml"   # k run nginx --image=nginx $do > pod.yaml
export now="--force --grace-period=0"  # k delete pod x $now
```

## Contexts (start of every task)

```bash
k config get-contexts          # * marks the current one
k config use-context <name>    # switch BEFORE creating anything
k config current-context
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
