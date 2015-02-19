I'm not actually developing with others yet but this is how I have been using git for my projects as of 2015 Feb (at the ones I'm actively working).

Branch dev:
This is my development branch which is where I'm working off all my active commmits and do a fair amount of testing.

Release/Commit to master:
 1) ensure that git status is clean
 2) Tag the checkout I'm ready to 'release'
    >> git tag -a vX.X
    >> git push <origin> vX.X
 3) Rebase my code 