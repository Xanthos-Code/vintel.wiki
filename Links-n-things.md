* Great link on using virtualenv to run [python 2 and python 3 side-by-side](http://joebergantine.com/blog/2015/apr/30/installing-python-2-and-python-3-alongside-each-ot/). One modification; I found these commands a better choice for creating my env, bypassing the alias:
`virtualenv -p `which python3` vintel_new`
 and 
`virtualenv -p `which python2` vintel_old`