#### Create a GPG private/public key-pair

You will need to create a key pair if you have not done so already.

Choose a password for your private key. This password will be required to decrypt files that have been encrypted with the public key.

If you do not need the private key on your server then you can create the key-pair on a local workstation and then just [export the public key](https://amourspirit.github.io/mega_scripts/GnuPGEncryptandDecrypt.html#export_public_key) on the local workstation. Then [import the public](https://amourspirit.github.io/mega_scripts/GnuPGEncryptandDecrypt.html#import_public_key) key to the server.

	~# gpg --full-generate-key
	gpg (GnuPG) 2.1.18; Copyright (C) 2017 Free Software Foundation, Inc.
	This is free software: you are free to change and redistribute it.
	There is NO WARRANTY, to the extent permitted by law.
	
	Please select what kind of key you want:
	(1) RSA and RSA (default)
	(2) DSA and Elgamal
	(3) DSA (sign only)
	(4) RSA (sign only)
	Your selection? 1
	RSA keys may be between 1024 and 4096 bits long.
	What keysize do you want? (2048) 4096
	Requested keysize is 4096 bits
	Please specify how long the key should be valid.
			0 = key does not expire
		<n>  = key expires in n days
		<n>w = key expires in n weeks
		<n>m = key expires in n months
		<n>y = key expires in n years
	Key is valid for? (0) 0
	Key does not expire at all
	Is this correct? (y/N) y
	
	GnuPG needs to construct a user ID to identify your key.
	
	Real name: bbserver
	Email address: bbserver@example.com
	Comment: bbserver gpg key
	You selected this USER-ID:
	"bbserver (bbserver gpg key) <bbserver@example.com>"
	
	Change (N)ame, (C)omment, (E)mail or (O)kay/(Q)uit? o
	We need to generate a lot of random bytes. It is a good idea to perform
	some other action (type on the keyboard, move the mouse, utilize the
	disks) during the prime generation; this gives the random number
	generator a better chance to gain enough entropy.
	We need to generate a lot of random bytes. It is a good idea to perform
	some other action (type on the keyboard, move the mouse, utilize the
	disks) during the prime generation; this gives the random number
	generator a better chance to gain enough entropy.
	gpg: key A7F44248C3A03D78 marked as ultimately trusted
	gpg: directory '/root/.gnupg/openpgp-revocs.d' created
	gpg: revocation certificate stored as '/root/.gnupg/openpgp-revocs.d/5296EB83E2DE759654EDA8E5A7F44248C3A03D78.rev'
	public and secret key created and signed.
	
	pub   rsa4096 2018-05-18 [SC]
		5296EB83E2DE759654EDA8E5A7F44248C3A03D78
		5296EB83E2DE759654EDA8E5A7F44248C3A03D78
	uid                      bbserver (bbserver gpg key) <bbserver@example.com>
	sub   rsa4096 2018-05-18 [E]