
A teeny-weeny guide to various certificate related operations.

Contents:
	1. 	How to generate an empty Certificate Signing Request (CSR)
	2.	Merge certificate and private key to a PKCS#12(PFX) file
	3.	Export private key from pfx file
	4.	Convert to different certificate formats


Edited: 2024.07.29 AAJ


--------------------------------------------------------------
1.	How to generate an empty Certificate Signing Request (CSR)
--------------------------------------------------------------

	[[Source](source: https://www.entrust.com/knowledgebase/ssl/how-is-a-certificate-signing-request-csr-generated-for-apache-http-server-using-openssl)]

[Source](source: https://www.entrust.com/knowledgebase/ssl/how-is-a-certificate-signing-request-csr-generated-for-apache-http-server-using-openssl)

	SHA-2 signing algorithm:

	Type the following command: 

		openssl req -new -newkey rsa:2048 –sha256 -nodes -keyout server.key -out server.csr

	PLEASE NOTE: Replace "server.key" and "server.csr" with your own values.

	If in doubt, use the following as certificate information;

	Issued country: DK
	State: Skanderborg
	Locality: Stilling
	Issued Org: Kamstrup AS
	Issued Org Unit: Group IT <or department which ordered this, eg. Service Hosting>
	Issued common name: <FQDN for certificate, eg. info.kamstrup.com>
	Email Address: domain@kamstrup.com,hkfn@kamstrup.com,aaj@kamstrup.com,mijb@kamstrup.com

	The newly created CSR is now ready to be imprinted on a new certificate.


--------------------------------------------
2.	Convert to different certificate formats
--------------------------------------------

	[https://cheapsslsecurity.com/p/convert-a-certificate-to-pem-crt-to-pem-cer-to-pem-der-to-pem/]

	There are four basic ways to manipulate certificates — you can view, transform, combine, or extract them.
	To transform one type of encoded certificate to anothernotepad — such as converting CRT to PEM, CER to PEM, 
	and DER to PEM — you’ll want to use the following commands:

	OpenSSL: Convert CRT to PEM:
		openssl.exe x509 -in cert.crt -out cert.pem

	OpenSSL: Convert CER to PEM
		openssl.exe x509 -in cert.cer -out cert.pem

	OpenSSL: Convert DER to PEM
		openssl.exe x509 -in cert.der -out cert.pem

	You can also use similar commands to convert PEM files to these different types of files as well.


------------------------------------------------------------
3.	Export private key from pfx file
------------------------------------------------------------

	[source: https://tecadmin.net/extract-private-key-and-certificate-files-from-pfx-file/]

	openssl pkcs12 -in input.pfx -nocerts -nodes -out output.key


------------------------------------------------------------
4.	Merge certificate public and private key to a PKCS#12(PFX) file
------------------------------------------------------------

	[source: https://www.sysadmins.lv/blog-en/how-to-join-certificate-and-private-key-to-a-pkcs12pfx-file.aspx]

	After creating a new certificate, use this command to merge new certificate and the private key into a .pfx file.

		openssl.exe pkcs12 –export –in newcertfile.crt –inkey privatekeyfile.key –out pfxfile.pfx
