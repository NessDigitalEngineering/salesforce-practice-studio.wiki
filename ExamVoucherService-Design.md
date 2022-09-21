# Overview
This page contains design aspects of the Exam Voucher Service

# Low-Level Design
## Class ExamVoucherService
This class contains business logic specific to Exam Voucher object

### Method encryptVoucherCode(List<Exam_Voucher__c> voucherRecords):List<Exam_Voucher__c>
This method calls EncryptDecryptService and returns List<Exam_Voucher__c> with an encrypted voucher code.

### Method decryptVoucherCode(List<Exam_Voucher__c> voucherRecords): List<Exam_Voucher__c>
This method calls EncryptDecryptService and returns List<Exam_Voucher__c> with decrypted voucher code.

### Method maskVoucherCode(List<Exam_Voucher__c> voucherRecords):List<Exam_Voucher__c>
This method masks the voucher code and keeps the first and last 4 characters. 
