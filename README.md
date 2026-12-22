# Form Validation Reference

A collection of commonly used **Regular Expressions (Regex)** and **HTML Date Validations** for form validation.

Validation patterns for common form fields, including names, passwords, Indian mobile numbers, Date, PIN codes, PAN cards, Aadhaar numbers, and email addresses.

---

## 1. Name Validation

**Purpose:** Validates a name containing only English letters and spaces, with a minimum of 2 and a maximum of 50 characters.

**Regex:**

```regex
^[A-Za-z ]{2,50}$
```

**Valid Examples:**
- `John Smith`
- `Aswanth`
- `David Miller`

**Invalid Examples:**
- `John123`
- `A`
- `John@Smith`

---

## 2. Password Validation

**Purpose:** Requires a minimum of 8 characters, including:
- At least one uppercase letter.
- At least one lowercase letter.
- At least one digit.
- At least one special character (`@$!%*?&`).

**Regex:**

```regex
^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$
```

**Valid Examples:**
- `Example@123`
- `Hello@2026`
- `Test@Pass1`

**Invalid Examples:**
- `example123` (No uppercase or special character)
- `EXAMPLE@123` (No lowercase letter)
- `Example@` (Less than 8 characters)

---

## 3. Contact Number (Indian Mobile)

**Purpose:** Validates an Indian mobile number with or without the optional `+91` country code. The number must contain 10 digits and start with 6–9.

**Regex:**

```regex
^(?:\+91)?[6-9]\d{9}$
```

**Valid Examples:**
- `9876543210`
- `8765432109`
- `+919876543210`

**Invalid Examples:**
- `1234567890`
- `+911234567890`
- `987654321`

---

## 4. Date Validation

HTML date inputs support `min` and `max` attributes to restrict selectable dates.

### 4.1. Prevent Previous Date Selection

**Purpose:** Allows users to select only today's date and future dates.

```html
<input type="date" name="txt_date" id="date1" min="" />

<script>
  document.getElementById("date1").min = new Date().toISOString().split("T")[0];
</script>
```

### 4.2. Prevent Future Date Selection

**Purpose:** Allows users to select only past dates and today's date.

```html
<input type="date" name="txt_date" id="date2" max="" />

<script>
  document.getElementById("date2").max = new Date().toISOString().split("T")[0];
</script>
```

### 4.3. Age-Based Date Validation (Minimum Age: 18)

**Purpose:** Allows users to select only dates that make them at least 18 years old.

```html
<input type="date" name="txt_dob" id="dob" max="" />

<script>
  let today = new Date();
  today.setFullYear(today.getFullYear() - 18);

  document.getElementById("dob").max = today.toISOString().split("T")[0];
</script>
```

**Expected Validation:**

| Validation | Allowed Dates |
|---|---|
| Previous date restriction | Today and future dates |
| Future date restriction | Past dates and today |
| Minimum age 18 | Dates on or before the 18-year cutoff |

**Note:** The JavaScript dynamically sets the date restrictions using the system date. HTML `min` and `max` attributes perform the actual date-range validation.

---

## 5. PIN Code (India)

**Purpose:** Validates a six-digit Indian postal PIN code starting with a digit between 1 and 9.

**Regex:**

```regex
^[1-9]\d{5}$
```

**Valid Examples:**
- `695001`
- `682001`
- `110001`

**Invalid Examples:**
- `012345`
- `69500`
- `6950012`

---

## 6. PAN Card (India)

**Purpose:** Validates the standard Indian PAN format containing:
- First 5 uppercase letters.
- Next 4 digits.
- Last 1 uppercase letter.

**Regex:**

```regex
^[A-Z]{5}[0-9]{4}[A-Z]$
```

**Valid Examples:**
- `ABCDE1234F`
- `BCDEF5678G`

**Invalid Examples:**
- `ABC123`
- `abcde1234f`
- `ABCDE123F`

**Note:** This checks the basic PAN format, not whether the PAN is officially issued or valid.

---

## 7. Aadhaar Number (India)

**Purpose:** Validates a 12-digit Aadhaar number starting with a digit between 2 and 9.

**Regex:**

```regex
^[2-9]\d{11}$
```

**Valid Examples:**
- `234567890123`
- `345678901234`

**Invalid Examples:**
- `123456789012`
- `23456789012`
- `2345678901234`

**Note:** This pattern checks the format only. It does not verify the Aadhaar checksum or whether the number is officially issued.

---

## 8. Email Validation

**Purpose:** Checks the basic format of an email address, including a username, `@` symbol, domain name, and extension.

**Regex:**

```regex
^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$
```

**Valid Examples:**
- `test@gmail.com`
- `john123@yahoo.com`
- `user.name@outlook.com`

**Invalid Examples:**
- `test@gmail`
- `test.com`
- `@gmail.com`
- `test@gmail.`

---

## Important Notes

1. Regex validates the format of input data, not whether the information is genuine or belongs to the user.
2. Always perform validation on both the client side and server side.
3. HTML `min` and `max` attributes are useful for date-range restrictions.
4. JavaScript can dynamically calculate date restrictions using the current system date.
5. Use proper date parsing to validate real calendar dates.
6. Aadhaar and other identification numbers may require additional checksum or official verification.
7. Do not store sensitive information such as passwords or identity numbers in plain text.
8. These regular expressions use JavaScript-compatible regex syntax and may need minor modifications for other programming languages.

---

## Technologies Used

- HTML5
- JavaScript
- Regular Expressions (Regex)

---

**Purpose:** This reference is intended for students and developers learning HTML form validation and JavaScript input validation. It can be reused as a quick reference during web development projects.
