# Regex Validations

A reference for commonly used regular expressions in form validation.

## 1. Name

**Purpose:** Validates a name containing only English letters and spaces, 2–50 characters.

```regex
^[A-Za-z ]{2,50}$
```

**Valid example:** `John Smith`  
**Invalid example:** `John123`

## 2. Email

**Purpose:** Checks the basic format of an email address.

```regex
^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$
```

**Valid example:** `test@gmail.com`  
**Invalid example:** `test@gmail`

## 3. Password

**Purpose:** Requires at least 8 characters, including uppercase, lowercase, a digit and a listed special character (@$!%*?&).

```regex
^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$
```

**Valid example:** `Example@123`  
**Invalid example:** `example123`

## 4. Contact Number (Indian Mobile)

**Purpose:** Checks for an Indian mobile number with or without the optional `+91` country code. The number must contain 10 digits and start with 6–9.

```regex
^(?:\+91)?[6-9]\d{9}$
```

**Valid examples:** `9876543210`, `+919876543210`  
**Invalid examples:** `1234567890`, `+911234567890`

## 5. Date (DD/MM/YYYY)

**Purpose:** Checks day, month and year format; does not verify actual calendar dates.

```regex
^(0[1-9]|[12]\d|3[01])/(0[1-9]|1[0-2])/\d{4}$
```

**Valid example:** `21/12/2026`  
**Invalid example:** `32/13/2026`

## 6. Username

**Purpose:** Allows 3–20 English letters, digits or underscores.

```regex
^[A-Za-z0-9_]{3,20}$
```

**Valid example:** `john_123`  
**Invalid example:** `ab`

## 7. PIN Code (India)

**Purpose:** Checks for a six-digit Indian postal PIN starting with 1–9.

```regex
^[1-9]\d{5}$
```

**Valid example:** `695001`  
**Invalid example:** `012345`

## 8. Numbers Only

**Purpose:** Allows one or more digits.

```regex
^\d+$
```

**Valid example:** `12345`  
**Invalid example:** `12a45`

## 9. Alphabet Only

**Purpose:** Allows one or more English letters.

```regex
^[A-Za-z]+$
```

**Valid example:** `Hello`  
**Invalid example:** `Hello1`

## 10. Alphanumeric

**Purpose:** Allows English letters and digits only.

```regex
^[A-Za-z0-9]+$
```

**Valid example:** `Hello123`  
**Invalid example:** `Hello@123`

## 11. PAN Card

**Purpose:** Checks the format of an Indian PAN: five uppercase letters, four digits and one uppercase letter.

```regex
^[A-Z]{5}[0-9]{4}[A-Z]$
```

**Valid example:** `ABCDE1234F`  
**Invalid example:** `ABC123`

## 12. Aadhaar Number

**Purpose:** Checks for 12 digits starting with 2–9; does not verify the checksum.

```regex
^[2-9]\d{11}$
```

**Valid example:** `234567890123`  
**Invalid example:** `123456789012`

## 13. Website URL

**Purpose:** Checks for a basic HTTP or HTTPS URL without whitespace; does not fully validate the hostname.

```regex
^https?://[^\s]+$
```

**Valid example:** `https://example.com`  
**Invalid example:** `example.com`

## 14. Decimal Number

**Purpose:** Allows a non-negative integer or decimal with one or two decimal places.

```regex
^\d+(\.\d{1,2})?$
```

**Valid example:** `123.45`  
**Invalid example:** `123.456`

## 15. GSTIN

**Purpose:** Checks the basic format of an Indian GST identification number; does not verify the checksum.

```regex
^\d{2}[A-Z]{5}\d{4}[A-Z][A-Z0-9]Z[A-Z0-9]$
```

**Valid example:** `22ABCDE1234F1Z5`  
**Invalid example:** `12345`

## JavaScript Usage

```javascript
const emailRegex = /^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$/;
const email = "test@gmail.com";

console.log(emailRegex.test(email) ? "Valid Email" : "Invalid Email");
```

## Notes

- Regex checks format, not whether a value is real or belongs to the user.
- Validate inputs on the server as well as the client.
- Use a date parser for real calendar dates and checksum validation where applicable.
- These patterns use JavaScript-style regex syntax; adapt them to your language if needed.
