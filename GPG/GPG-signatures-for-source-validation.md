GPG signatures for source validation

As we all know, today more than ever before, it is crucial to be able to trust our computing environments. One of the main difficulties that package maintainers of Linux distributions face, is the difficulty to verify the authenticity and the integrity of the source code.

The Arch Linux team would appreciate it if you would provide us GPG signatures in order to verify easily and quickly your source code releases.

**Overview of the required tasks:**
* You can use [GPGithub](https://github.com/NicoHood/gpgithub) to automate the process
* [ ] Create and/or use a 4096-bit RSA keypair for the file signing
* Keep your key secret, use a strong unique passphrase for the key
* [ ] Upload the public key to a key server and publish the [full fingerprint](https://lkml.org/lkml/2016/8/15/445)
* [ ] Sign every new commit and tag
* [ ] Create signed compressed release archives
* The key may be used for [email encryption](https://www.enigmail.net/index.php/en/) too

**Additional Information:**
* https://github.com/NicoHood/gpgithub
* https://help.github.com/categories/gpg/
* https://wiki.archlinux.org/index.php/GnuPG
* https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work
* https://www.qubes-os.org/doc/verifying-signatures/
* https://developers.google.com/web/fundamentals/security/encrypt-in-transit/why-https

Thanks in advance.