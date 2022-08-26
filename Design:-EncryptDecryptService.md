# Overview
This page contains design aspects of the Encryption and Decryption Service

# High-Level Design
## Encryption
![Encryption](https://user-images.githubusercontent.com/102808229/186357513-83085f59-3506-4bca-a688-ce66473c3d02.png)

## Decryption
![Decryption](https://user-images.githubusercontent.com/102808229/186357667-47abbacb-b2ef-47ed-8fdf-1ffd3d1c80f1.png)

# Low-Level Design
## Class EncryptDecryptService
This is a singleton class responsible to encrypt and decrypt the voucher codes.

### Class Variables
* Class instance variable
> `private static EncryptDecryptService instance = null;`
* Private key
> `private String privateKey`
* Algorithm
> `private String algorithm`
* Initialization Vector
> `private String iv`

### Constructor
The constructor calls the getConfig method to retrieve the private key, algorithm, and IV from MDT. 

### Public Method getInstance()
#### public static EncryptDecryptService getInstance()
This method checks whether there is existing instance of class. If not, it creates one.

### Public Method encryptData(String data): String
This method encrypts the data and returns encrypted values as string

### Public Method decryptData(String encryptedData): String
This method decrypts the encrypted data and returns as a string

### Private Method getConfig(): void
This method retrieves private key, algorithm, and IV from MDT and sets them to class variables. 