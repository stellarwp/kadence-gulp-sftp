# [gulp](http://gulpjs.com)-sftp-clean

> Upload files via SSH

Fork of [https://github.com/rudchenkos/gulp-sftp](rudchenkos) which is a fork of [https://github.com/gtg092x/gulp-sftp](gtg092x) just to clean all the folder thanks to rudchenkos, I added removing the top-level directory.

## Connecting to older servers

Since the upgrade to `ssh2` 1.x, the outdated `diffie-hellman-group14-sha1` key exchange is off by default. If an old server fails with `no matching key exchange algorithm`, turn it back on for that server with the `algorithms` option:

```js
sftp( {
	host: 'example.com',
	user: 'deploy',
	algorithms: {
		kex: { append: [ 'diffie-hellman-group14-sha1' ] }
	}
} )
```

`algorithms` is passed straight to [`ssh2`](https://github.com/mscdex/ssh2#client-methods). Update the server instead if you can.
