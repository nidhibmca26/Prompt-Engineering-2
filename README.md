# Prompt-Engineering-2

### Q1. 
Write a prompt that would generate a secure login validation function with
the following requirements:
• Input validation for email and password
• Password hashing using bcrypt
• Rate limiting considerations
• Error handling for common edge cases

### Prompt:
Write a simple and secure Python function for login validation that takes an email address and password as inputs. The function should validate the email format using a regular expression and check that the password meets the required length. Use bcrypt to securely hash the password with 12 salt rounds. Include a basic rate-limiting mechanism to prevent brute-force attacks by restricting repeated login attempts. Make sure the code handles common errors and invalid inputs gracefully and returns clear, user-friendly error messages. Follow Python's PEP 8 coding standards and include a proper docstring explaining the function's parameters, return values, and purpose. Keep the implementation in one complete, easy-to-understand code block without making it unnecessarily complicated.

| Sample Input | Expected Output |
|---|---|
| user@gmail.com / SecurePass123! | Valid Login |
| usergmail.com / SecurePass123! | Invalid Email |
| user@gmail.com / abc | Password Too Short |
| Empty email / SecurePass123! | Email Required |
| user@gmail.com / Empty password | Password Required |
| Empty email / Empty password | Required Fields |
| user@gmail.com / WrongPass123! | Invalid Password |
| 5 consecutive failed login attempts | Too Many Attempts |
