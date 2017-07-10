# Git commit and push

There are few cases when we need to commit and push files using the console (gitbash). Two cases specifically:

- Do exists large number of files.
- Do exists heavy files (files > 5 MB)

The following steps make clear how to perform these activities using the console

1.- Check the origin repository
 
```
git remote -v
```

2.-  Add all the files. Dot `(.)` represent the whole group of files.

```
git add .
```

3.- Commit files

```
git commit -m
```

4.- Push to the GitHub origin

```
git push origin master
```

