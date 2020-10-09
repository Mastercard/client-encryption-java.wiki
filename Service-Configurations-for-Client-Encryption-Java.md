## Table of Contents
- [Overview](#overview)
- [Configurations](#configurations)
    - [MDES Token Connect](#mdes-token-connect)
    - [MDES Digital Enablement API](#mdes-digital-enablement-api)
    - [Installment APIs for Financial and Non-Financial Institutions](#installment-apis-for-financial-and-non-financial-institutions)
    - [Payment Account Management](#payment-account-management)
    - [Payment Account Reference Inquiry](#payment-account-reference-inquiry)
    - [Mastercard Pay on Demand](#mastercard-pay-on-demand)
    - [Mastercard QR for Merchant Aggregators](#mastercard-qr-for-merchant-aggregators)
    - [Mastercard Directory Services](#mastercard-directory-services)
    - [Buyer Payment Agent](#buyer-payment-agent)
    - [Supplier Payment Agent](#supplier-payment-agent)

## Overview <a name="overview"></a>
Predefined service configurations for the [Java client encryption](https://github.com/Mastercard/client-encryption-java) library.

## Configurations <a name="configurations"></a>

### [MDES Token Connect](https://developer.mastercard.com/documentation/mdes-token-connect) <a name="mdes-token-connect"></a>

```java
FieldLevelEncryptionConfig config = FieldLevelEncryptionConfigBuilder.aFieldLevelEncryptionConfig()
        .withEncryptionPath("$.pushFundingAccount.encryptedPayload.encryptedData", "$.pushFundingAccount.encryptedPayload")
        .withEncryptionCertificate(encryptionCertificate)
        .withOaepPaddingDigestAlgorithm("SHA-512")
        .withEncryptedValueFieldName("encryptedData")
        .withEncryptedKeyFieldName("encryptedKey")
        .withIvFieldName("iv")
        .withOaepPaddingDigestAlgorithmFieldName("oaepHashingAlgorithm")
        .withEncryptionCertificateFingerprintFieldName("publicKeyFingerprint")
        .withFieldValueEncoding(FieldValueEncoding.HEX)
        .build();
```

### [MDES Digital Enablement API](https://developer.mastercard.com/documentation/mdes-digital-enablement-api) <a name="mdes-digital-enablement-api"></a>

```java
FieldLevelEncryptionConfig config = FieldLevelEncryptionConfigBuilder.aFieldLevelEncryptionConfig()
        .withEncryptionPath("$.cardInfo.encryptedData", "$.cardInfo") // Before version 1.2.9
        .withEncryptionPath("$.fundingAccountInfo.encryptedPayload.encryptedData", "$.fundingAccountInfo.encryptedPayload")
        .withEncryptionPath("$.encryptedPayload.encryptedData", "$.encryptedPayload")
        .withDecryptionPath("$.tokenDetail", "$.tokenDetail.encryptedData")
        .withDecryptionPath("$.encryptedPayload", "$.encryptedPayload.encryptedData")
        .withEncryptionCertificate(encryptionCertificate)
        .withDecryptionKey(decryptionKey)
        .withOaepPaddingDigestAlgorithm("SHA-512")
        .withEncryptedValueFieldName("encryptedData")
        .withEncryptedKeyFieldName("encryptedKey")
        .withIvFieldName("iv")
        .withOaepPaddingDigestAlgorithmFieldName("oaepHashingAlgorithm")
        .withEncryptionCertificateFingerprintFieldName("publicKeyFingerprint")
        .withFieldValueEncoding(FieldValueEncoding.HEX)
        .build();
```

### Installment APIs for [Financial](https://developer.mastercard.com/documentation/installments-api-fi) and [Non-Financial](https://developer.mastercard.com/documentation/installments-api-non-fi) Institutions <a name="installment-apis-for-financial-and-non-financial-institutions"></a>

```java
FieldLevelEncryptionConfig config = FieldLevelEncryptionConfigBuilder.aFieldLevelEncryptionConfig()
        .withEncryptionPath("$.calculatorReqData.primaryAccountNumber", "$.calculatorReqData")
        .withEncryptionPath("$.configReqData.primaryAccountNumber", "$.configReqData")
        .withEncryptionPath("$.processInstallmentReqData.primaryAccountNumber", "$.processInstallmentReqData")
        .withEncryptionPath("$.receiveIssuerApprReqData.primaryAccountNumber", "$.receiveIssuerApprReqData")
        .withEncryptionCertificate(encryptionCertificate)
        .withOaepPaddingDigestAlgorithm("SHA-256")
        .withEncryptedValueFieldName("primaryAccountNumber")
        .withEncryptedKeyFieldName("wrappedKey")
        .withIvFieldName("iv")
        .withFieldValueEncoding(FieldValueEncoding.BASE64)
        .build();
```

### [Payment Account Management](https://developer.mastercard.com/payment-account-management/documentation/) <a name="payment-account-management"></a>

```java
FieldLevelEncryptionConfig config = FieldLevelEncryptionConfigBuilder.aFieldLevelEncryptionConfig()
        .withEncryptionPath("$.encryptedPayload.encryptedData", "$.encryptedPayload")
        .withDecryptionPath("$.encryptedPayload", "$.encryptedPayload.encryptedData")
        .withEncryptionCertificate(encryptionCertificate)
        .withDecryptionKey(decryptionKey)
        .withOaepPaddingDigestAlgorithm("SHA-512")
        .withEncryptedValueFieldName("encryptedData")
        .withEncryptedKeyFieldName("encryptedKey")
        .withIvFieldName("iv")
        .withOaepPaddingDigestAlgorithmFieldName("oaepHashingAlgorithm")
        .withEncryptionCertificateFingerprintFieldName("publicKeyFingerprint")
        .withFieldValueEncoding(FieldValueEncoding.HEX)
        .build();
```

### [Payment Account Reference Inquiry](https://developer.mastercard.com/product/payment-account-reference-inquiry/) <a name="payment-account-reference-inquiry"></a>

```java
FieldLevelEncryptionConfig config = FieldLevelEncryptionConfigBuilder.aFieldLevelEncryptionConfig()
        .withEncryptionPath("$.encryptedPayload.encryptedData", "$.encryptedPayload")
        .withDecryptionPath("$.encryptedPayload", "$.encryptedPayload.encryptedData")
        .withEncryptionCertificate(encryptionCertificate)
        .withDecryptionKey(decryptionKey)
        .withOaepPaddingDigestAlgorithm("SHA-512")
        .withEncryptedValueFieldName("encryptedData")
        .withEncryptedKeyFieldName("encryptedKey")
        .withIvFieldName("iv")
        .withOaepPaddingDigestAlgorithmFieldName("oaepHashingAlgorithm")
        .withEncryptionCertificateFingerprintFieldName("publicKeyFingerprint")
        .withFieldValueEncoding(FieldValueEncoding.HEX)
        .build();
```

### [Mastercard Pay on Demand](https://developer.mastercard.com/product/mastercard-pay-on-demand) <a name="mastercard-pay-on-demand"></a>

```java
FieldLevelEncryptionConfig config = FieldLevelEncryptionConfigBuilder.aFieldLevelEncryptionConfig()
        .withDecryptionPath("$", "$.items")
        .withDecryptionKey(decryptionKey)
        .withOaepPaddingDigestAlgorithm("SHA-512")
        .withEncryptedValueFieldName("items")
        .withEncryptedKeyFieldName("encryptedKey")
        .withIvFieldName("iv")
        .withOaepPaddingDigestAlgorithmFieldName("oaepHashingAlgorithm")
        .withFieldValueEncoding(FieldValueEncoding.BASE64)
        .build();
```

### [Mastercard QR for Merchant Aggregators](https://developer.mastercard.com/documentation/mpqr-transaction-notification-service) <a name="mastercard-qr-for-merchant-aggregators"></a>

```java
FieldLevelEncryptionConfig config = FieldLevelEncryptionConfigBuilder.aFieldLevelEncryptionConfig()
        .withDecryptionPath("$", "$.items")
        .withDecryptionKey(decryptionKey)
        .withOaepPaddingDigestAlgorithm("SHA-512")
        .withEncryptedValueFieldName("items")
        .withEncryptedKeyFieldName("encryptedKey")
        .withIvFieldName("iv")
        .withOaepPaddingDigestAlgorithmFieldName("oaepHashingAlgorithm")
        .withFieldValueEncoding(FieldValueEncoding.BASE64)
        .build();
```

### [Mastercard Directory Services](https://developer.mastercard.com/documentation/mastercard-directory-services) <a name="mastercard-directory-services"></a>

```java
FieldLevelEncryptionConfig config = FieldLevelEncryptionConfigBuilder.aFieldLevelEncryptionConfig()
        .withEncryptionPath("$", "$.encrypted_payload")
        .withDecryptionPath("$.encrypted_payload", "$")
        .withEncryptionCertificate(encryptionCertificate)
        .withDecryptionKey(decryptionKey)
        .withOaepPaddingDigestAlgorithm("SHA-256")
        .withEncryptedValueFieldName("data")
        .withEncryptedKeyHeaderName("x-encrypted-key")
        .withIvHeaderName("x-iv")
        .withOaepPaddingDigestAlgorithmHeaderName("x-oaep-hashing-algorithm")
        .withEncryptionKeyFingerprintHeaderName("x-public-key-fingerprint")
        .withFieldValueEncoding(FieldValueEncoding.BASE64)
        .build();
```

### [Buyer Payment Agent](https://developer.mastercard.com/product/b2b-payments-service) <a name="buyer-payment-agent"></a>

```java
FieldLevelEncryptionConfig config = FieldLevelEncryptionConfigBuilder.aFieldLevelEncryptionConfig()
        .withEncryptionCertificate(encryptionCertificate) 
        .withDecryptionKey(decryptionKey) 
        .withEncryptionPath("$.card", "$.encryptedCard")
        .withDecryptionPath("$.encryptedCard", "$.card")
        .withDecryptionPath("$.encryptedSupplierBankAccount", "$.supplierBankAccount")
        .withOaepPaddingDigestAlgorithm("SHA-256") 
        .withEncryptedValueFieldName("encryptedValue") 
        .withEncryptedKeyFieldName("encryptedKey")
        .withIvFieldName("iv") 
        .withOaepPaddingDigestAlgorithmFieldName("oaepPaddingDigestAlgorithm")
        .withEncryptionKeyFingerprintFieldName("publicKeyFingerprint")
        .withFieldValueEncoding(FieldLevelEncryptionConfig.FieldValueEncoding.BASE64) 
        .build();
```

### [Supplier Payment Agent](https://developer.mastercard.com/product/b2b-payments-service) <a name="supplier-payment-agent"></a>

```java
FieldLevelEncryptionConfig config = FieldLevelEncryptionConfigBuilder.aFieldLevelEncryptionConfig()
        .withDecryptionKey(decryptionKey)
        .withDecryptionPath("$.encryptedCard", "$.card")
        .withEncryptionPath("$.supplierBankAccount", "$.encryptedSupplierBankAccount")
        .withDecryptionPath("$.encryptedSupplierBankAccount", "$.supplierBankAccount")
        .withOaepPaddingDigestAlgorithm("SHA-256")
        .withEncryptedValueFieldName("encryptedValue")
        .withEncryptedKeyFieldName("encryptedKey")
        .withIvFieldName("iv")
        .withOaepPaddingDigestAlgorithmFieldName("oaepPaddingDigestAlgorithm")
        .withEncryptionKeyFingerprintFieldName("publicKeyFingerprint")
        .withFieldValueEncoding(FieldLevelEncryptionConfig.FieldValueEncoding.BASE64)
        .build();
```
