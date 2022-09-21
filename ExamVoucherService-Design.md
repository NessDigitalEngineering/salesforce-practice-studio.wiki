# Overview
This page contains design aspects of the Exam Voucher Service

# Low-Level Design
## Class ExamVoucherService
This class contains business logic specific to Exam Voucher object

### Method encryptVoucherCode(String voucherCode):String
This method calls EncryptDecryptService and returns an encrypted voucher code.

### Method decryptVoucherCode(String encyrptedVoucherCode): String
This method calls EncryptDecryptService and returns decrypted voucher code.

### Method maskVoucherCode(String voucherCode):String
This method masks the voucher code and keeps the first and last 4 characters. 
