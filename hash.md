= Hash =
From [https://shapeshed.com/unix-sha1sum/#how-to-get-the-sha-1-of-a-file here]
Hash:
* <code>sha1sum <CONTENT></code>
* on empty REAME.md, <code>sha1sum README.md</code> gives  da39a3ee5e6b4b0d3255bfef95601890afd80709
* check file integrity: 
** output a file SHA-1 on another file named <FILE>.sha1
** transfer them both
** run <code>sha1sum -c <FILE>.sha1 </code>, will output OK if match
