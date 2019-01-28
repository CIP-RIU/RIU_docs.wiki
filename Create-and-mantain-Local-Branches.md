While we developing or enhancing in-house tools, we face two situations:

1. Create an stable version,
2. Based on the stable version, make improvements with new changes for next releases.

According to this, we create this guidelines:

- The first step consist on checking the current branches:

<pre>$ git branch -v </pre>

- Create a new branch

<pre>$ git branch new_branch_name </pre>

- Check again to see what are my branches and which is the current used branch (denoted by *)

<pre>$ git branch -v </pre>

- Later, switch to the new branch named _new_branch_name_

<pre>$ git checkout new_branch_name </pre>

- Push to Github

 <pre>$ git push origin new_branch_name </pre>


- Pull branch changes (from Github) to local branch (PC)

<pre>$ git pull origin local-branch </pre>


- Update changes from _master_ to _new_brach_ (Pending)
- Rebase and Merge branches. (Pending)



## References
Further details, here more information: [Git tutorial: Manage branches](https://nicercode.github.io/git/branches.html)


