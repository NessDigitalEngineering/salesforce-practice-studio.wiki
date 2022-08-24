# Overview
This page contains design aspects of the Encryption Service

# High-Level Design


# Low-Level Design
## Class EncryptionService
This is a singleton class responsible to encrypt and decrypt the voucher codes.

### Class Variables
* Class instance variable
> `private static EncryptionService instance = null;`
* Private key
> `private String privateKey`
* Algorithm
> `private String algorithm`
* Initialization Vector
> `private String iv`

### Constructor
The constructor calls the getKey method to retrieve the private key, algorithm, and IV from MDT. 

### Public Method getInstance()
#### public static EncryptionService getInstance()
This method checks whether there is existing instance of class. If not, it creates one.

### Public Method encryptData(String data): String
This method encrypts the data and returns encrypted values as string

### Public Method decryptData(String encryptedData): String
This method decrypts the encrypted data and returns as a string

### Private Method getKeys(): void
This method retrieves private key, algorithm, and IV from MDT and sets it to class variables. 