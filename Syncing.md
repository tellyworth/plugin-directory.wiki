This is a subtree fork of the plugin-directory plugin from the dotorg github mirror: https://github.com/WordPress/wordpress.org

It was created using this method: https://stackoverflow.com/questions/24577084/forking-a-sub-directory-of-a-repository-on-github-and-making-it-part-of-my-own-r

Noting here for my own convenience the method of syncing from upstream, since it's more complex than usual:

```
git checkout upstream-master
git pull
git subtree split --prefix=wordpress.org/public_html/wp-content/plugins/plugin-directory --onto upstream-plugin-directory -b upstream-plugin-directory
git checkout master
git rebase upstream-plugin-directory
```

