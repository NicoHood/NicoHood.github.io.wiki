# How to sign sources with GPG in under 5 minutes
##### Steps required for signing sources:
* Generate new GPG key
* Submit your key to a keyserver
* Sign the sources

##### With GPG you are able to:
* Sign source tarballs
* Sign git commits and tags
* Encrypt and sign emails

## Generate new GPG key
If you don't have a GPG key yet, create a new one first.
You can use ECC (Curve 25519) or RSA (4096 bits) for a strong key.

**Make sure that your secret key is stored somewhere safe and use a unique strong password.**

```bash
gpg --full-gen-key --expert
(9) ECC and ECC
(1) Curve 25519
5y
```

```
gpg: key 3805EF58CCFDA6AE marked as ultimately trusted
gpg: directory '/home/arch/.gnupg/openpgp-revocs.d' created
gpg: revocation certificate stored as '/home/arch/.gnupg/openpgp-revocs.d/9DCA8286C993F474A160CE8A3805EF58CCFDA6AE.rev'
public and secret key created and signed.

pub   ed25519 2016-12-04 [SC] [expires: 2017-12-04]
      9DCA8286C993F474A160CE8A3805EF58CCFDA6AE
      9DCA8286C993F474A160CE8A3805EF58CCFDA6AE
uid                      testname <testmail@test.test>
sub   cv25519 2016-12-04 [E] [expires: 2017-12-04]
```

The generated key has the fingerprint `9DCA8286C993F474A160CE8A3805EF58CCFDA6AE`
in this example. Share it with others so they can verify your source.

[Read more](https://wiki.archlinux.org/index.php/GnuPG#Create_key_pair)

If you ever move your installation make sure to backup `~/.gnupg/` as it
contains the private key and the revocation certificate.

[Read more](https://wiki.archlinux.org/index.php/GnuPG#Revoking_a_key)

## Submit your key to a keyserver

To make the public key widely available, upload it to a key server.
```bash
gpg --keyserver hkps://hkps.pool.sks-keyservers.net --send-keys 9DCA8286C993F474A160CE8A3805EF58CCFDA6AE
```

Now the user can get your key by requesting the fingerprint from the keyserver:
```bash
gpg --keyserver hkps://hkps.pool.sks-keyservers.net --recv-keys 9DCA8286C993F474A160CE8A3805EF58CCFDA6AE
```
[Read more](https://wiki.archlinux.org/index.php/GnuPG#Use_a_keyserver)

## Sign the sources
Verify the content of the tarball that you want to sign and then run:
```bash
gpg --armor --detach-sign mysoftware-0.4.tar.gz
```
[Read more](https://wiki.archlinux.org/index.php/GnuPG#Make_a_detached_signature)

To not need to retype your password every time for signing you can also use
[gpg-agent](https://wiki.archlinux.org/index.php/GnuPG#gpg-agent).

This gives you a file called `mysoftware-0.4.tar.gz.asc` which is the GPG
signature. You can also rename it to the file ending `.sig`. Publish it along
with your source tarball and let everyone know to first verify the signature
after downloading.

```bash
gpg --verify mysoftware-0.4.tar.gz.asc
```
[Read more](https://wiki.archlinux.org/index.php/GnuPG#Verify_a_signature)

## Appendix

### Sign github sources
Make sure to first verify the content of the github tarball when [signing it](https://wiki.debian.org/Creating%20signed%20GitHub%20releases).

### Signed git history
You can also [sign the whole git history and its tags](https://help.github.com/categories/gpg/).

### Email encryption
You can also use this key for email encryption
with [enigmail and thunderbird](https://wiki.archlinux.org/index.php/thunderbird#EnigMail_-_Encryption).

### Extend expiration date
If your key expires soon you can update the expiration date. Don't forget to
reupload the key to a key server then.

```bash
gpg --edit-key 9DCA8286C993F474A160CE8A3805EF58CCFDA6AE
gpg> key 0
gpg> expire
1y
gpg> key 1
gpg> expire
1y
gpg> save
gpg> quit
```
[Read more](https://wiki.archlinux.org/index.php/GnuPG#Key_maintenance)
