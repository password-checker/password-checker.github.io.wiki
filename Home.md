# Password Checker Data Repository

This repository contains the password hashes of [';--have i been pwned?](https://haveibeenpwned.com/Passwords). 
It contains all SHA-1 hashes of all collected leaked passwords.

You can use the [jsDelivr](https://www.jsdelivr.com/) CDN provider to access the files.

## Example

see https://password-checker.github.io/

## Instructions

You want to check the password "secret".

1. Convert the password into a SHA-1 hash. It is `E5E9FA1BA31ECD1AE84F75CAAA474F3A663F05F4`. Pay attention to upper case of the letters.
2. Build a URL
     * URL-Template: `https://cdn.jsdelivr.net/gh/password-checker/data-v<first sign of version>-<first sign of hash>@<version>/<first three signs of hash>/<fourth and fifth signs of hash>.txt`
     * In Example: https://cdn.jsdelivr.net/gh/password-checker/data-v8-E@8.0.0/E5E/9F.txt
3. Collect the file behind the URL.
4. Search the file for the rest of the hash. In the example, this is `A1BA31ECD1AE84F75CAAA474F3A663F05F4`.
5. In the example you can find the line `A1BA31ECD1AE84F75CAAA474F3A663F05F4:352091`. This means that first, the password is known and second, the password was used in 352091 cases.
6. If you cannot find the rest of the hash, it means that the password is not known in the database.

Or:

You can clone the repositories and provide the hashes yourself. That's 30 GB of data (w/o .git folder).

Or:

You can download the original file yourself and split it with this program: [file_data_splitter](https://github.com/password-checker/file_data_splitter).