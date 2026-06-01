# lug

manage TeX Local User Group web pages

## Properties

|key|value|
|-:|:-|
|  script:|lug|
|   short:|manage TeX Local User Group web pages|
|    type:|bash|
|  author:|Wybo Dekker|
|   email:|[wybodekker@me.com](mailto:wybodekker@me.com)|
| version:|3.03|
| license:|GNU General Public License|
|   intro:|lug can be used to to (re-)create the web pages of|
|         |the LUG database. This script must be executed in its|
|         |own directory. After the script has been executed, this|
|         |directory will contain the web site for the Electronic LUG|
|         |Database (www.ntg.nl/lug).  If you run lug for the first|
|         |time, do so, with the -f option, in a directory containing|
|         |the script only; it wil then create all needed files and|
|         |directories in it.  If you change anything in the files|
|         |just created and want to keep those changes, run lug -c to|
|         |store all changes in the lug script and remove all other|
|         |files. Running lug -f again will then restore the files|
|         |with the applied changes.|

## Options

|option|description|
|:-|:-|
|-h,--help	|print short help and exit|
|-H,--Help	|print full documentation via less and exit|
|-V,--version	|print version and exit|
|-c,--clean	|remove all files that can be re-created|
|-f,--full	|re-create all files|
|-e,--extras=X	|re-create X, where X can be one of:|
|		|labels.pdf lugs.pdf lugs.html index.html inlinks.inc links.inc|
|		|(not needed by users, Makefile uses it)|
|-s,--sync=X	|with optional argument (X)|
|		|synchronize the lug page at |www.ntg.nl/X| with the|
|		|current directory; the default for |X| is |lug||
