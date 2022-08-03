# Overview
This page contains design aspects of the Voucher Assignment

# High-Level Design

# Low-Level Design
## Class CredentialExamAttemptService
Service class containing business logic for Credential Exam Attempt object

### Method getExamAttemptsForUser(String userId)
This method retrieves exam attempts for given user.

### Method createExamAttempt(Credential_Exam_Attempt__c examAttemptRecord)
This method creates exam attempt record.

### Method updateExamDate(String examAttemptRecordId, DateTime dt)
This method updates exam date for a given Exam attempt record

### Method updateExamStatus(String examAttemptRecordId, String examStatus)
This method updates exam attempt status


