# Ex.No.6 AI-Assisted Programming and Debugging

# Date: 06-12-2026
# Register no.212224220094
# Aim: 
To write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights using Multiple AI Tools.

## AI TOOLS REQUIRED
1. ChatGPT
2. Google Gemini
3. Python IDE / VS Code
4. Online Python, C and Java compilers
   
## EXPLANATION
AI-assisted programming uses Artificial Intelligence tools to generate, analyse, debug and optimize computer programs.

In this experiment, different AI tools are used as programming assistants to develop a Currency Converter application using Python, C and Java.

The experiment involves generating code, identifying programming errors, improving code efficiency, explaining time and space complexity, generating unit test cases and comparing AI-generated code.

## SELECTED APPLICATION
**Project Title: Currency Converter Application**

**Problem Statement:**

Converting currencies manually is difficult because exchange rates change frequently. A currency converter application is required to convert one currency into another using exchange rates obtained from a free API.
**1. PERSONA PATTERN PROMPT**
**Prompt:**

Act as an experienced software programmer and AI engineer. Develop a simple Currency Converter application using Python, C and Java. The application should accept an amount, source currency and target currency from the user. Fetch the exchange rate using a free API and calculate the converted amount. Generate simple code with suitable comments and error handling.
**2. PYTHON CODE GENERATION**
**Prompt given to ChatGPT:**

Write a Python program to convert currencies using a free Exchange Rate API. Accept the amount, source currency and target currency from the user. Display the converted amount and handle invalid inputs and API errors.

**AI-Generated Python Code:**

```
import requests

try:
    amount = float(input("Enter amount: "))
    source = input("Enter source currency: ").upper()
    target = input("Enter target currency: ").upper()

    if amount <= 0:
        print("Invalid amount")
    else:
        url = f"https://open.er-api.com/v6/latest/{source}"
        response = requests.get(url, timeout=10)
        data = response.json()

        rate = data["rates"][target]
        result = amount * rate

        print("Converted Amount:", round(result, 2), target)

except ValueError:
    print("Enter a valid amount")

except requests.exceptions.RequestException:
    print("API connection error")

except KeyError:
    print("Invalid currency code")
```

**Sample Output:**

<img width="416" height="85" alt="Screenshot 2026-12-06 204209" src="https://github.com/user-attachments/assets/00baac10-7cd9-473f-9dba-3943e2d71793" />

## 3. C CODE GENERATION
**Prompt given to Google Gemini:**

Generate a C program to convert currencies using a free Exchange Rate API. Accept an amount, source currency and target currency and display the converted amount.

**AI-Generated C Code:**

```

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <curl/curl.h>

int main() {
    double amount, rate, result;
    char source[10], target[10];

    printf("Enter amount: ");
    scanf("%lf", &amount);

    printf("Enter source currency: ");
    scanf("%9s", source);

    printf("Enter target currency: ");
    scanf("%9s", target);

    if (amount <= 0) {
        printf("Invalid amount");
        return 0;
    }

    printf("API request required for %s to %s\n",
           source, target);

    printf("Use libcurl to fetch the exchange rate.\n");

    return 0;
}
```
**Sample Output:**

```
Enter amount: 100
Enter source currency: USD
Enter target currency: INR

API request required for USD to INR
Use libcurl to fetch the exchange rate.
```

## 4. JAVA CODE GENERATION

**Prompt given to ChatGPT:**

Write a Java program to convert currencies using a free Exchange Rate API. Accept user input and display the converted amount using HTTP requests.

**AI-Generated Java Code:**

```
import java.util.Scanner;
import java.net.*;
import java.net.http.*;
import java.util.regex.*;

public class CurrencyConverter {
    public static void main(String[] args) {
        try {
            Scanner sc = new Scanner(System.in);

            System.out.print("Enter amount: ");
            double amount = sc.nextDouble();
            sc.nextLine();

            System.out.print("Enter source currency: ");
            String source = sc.nextLine().toUpperCase();

            System.out.print("Enter target currency: ");
            String target = sc.nextLine().toUpperCase();

            String url =
                "https://open.er-api.com/v6/latest/" + source;

            HttpClient client = HttpClient.newHttpClient();

            HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create(url))
                .build();

            HttpResponse<String> response =
                client.send(request,
                HttpResponse.BodyHandlers.ofString());

            Pattern p = Pattern.compile(
                "\"" + target + "\"\\s*:\\s*([0-9.]+)");

            Matcher m = p.matcher(response.body());

            if (amount > 0 && m.find()) {
                double rate = Double.parseDouble(m.group(1));
                double result = amount * rate;

                System.out.println(
                    "Converted Amount: " + result + " " + target);
            } else {
                System.out.println("Invalid amount or currency");
            }

            sc.close();

        } catch (Exception e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

**Sample Output:**

```
Enter amount: 100
Enter source currency: USD
Enter target currency: INR

Converted Amount: 8950.0 INR
```

## 5. BUG IDENTIFICATION AND DEBUGGING
The generated programs were analysed to identify possible errors.
Bug Identified	Description	Solution
**Invalid amount**	Negative amount entered	Add amount validation
**Case sensitivity**	Currency codes in lowercase	Convert to uppercase
**API connection error**	Internet connection unavailable	Add exception handling
**Invalid currency**	Unsupported currency code	Validate currency code
**Missing exchange** rate	Target currency unavailable	Check API response

## 6. OPTIMIZED PYTHON CODE

The original Python code can be improved by adding input validation and a separate function.

```
import requests

def convert_currency(amount, source, target):

    if amount <= 0:
        return "Invalid Amount"

    source = source.upper()
    target = target.upper()

    try:
        url = f"https://open.er-api.com/v6/latest/{source}"
        response = requests.get(url, timeout=10)
        response.raise_for_status()

        data = response.json()

        if data["result"] != "success":
            return "Invalid Currency"

        rate = data["rates"][target]
        result = amount * rate

        return round(result, 2)

    except requests.exceptions.RequestException:
        return "API Connection Error"

    except KeyError:
        return "Invalid Currency"


amount = float(input("Enter amount: "))
source = input("Enter source currency: ")
target = input("Enter target currency: ")

print("Converted Amount:",
      convert_currency(amount, source, target))
```

**Sample Output:**

```
Enter amount: 100
Enter source currency: USD
Enter target currency: INR

Converted Amount: 8950.0
```

## 7. TIME AND SPACE COMPLEXITY ANALYSIS
Operation	Time Complexity	Space Complexity
**Input**reading	O(1)	O(1)
**API request**	Depends on network	O(n)
**Exchange rate search**	O(n)	O(1) additional
**Currency calculation**	O(1)	O(1)
**Overall**	O(n), excluding network delay	O(n)

Here, n represents the size of the API response.

## 8. UNIT TEST CASE GENERATION
The following test cases are used to verify the Python program.
Test Case	Input	Expected Output
1	100, USD, INR	Converted amount displayed
2	50, EUR, USD	Converted amount displayed
3	0, USD, INR	Invalid Amount
4	-100, USD, INR	Invalid Amount
5	100, ABC, INR	Invalid Currency
6	No internet	API Connection Error

## 9. COMPARISON OF MULTIPLE AI TOOLS
Evaluation Criteria	ChatGPT	Google Gemini
Code generation	Generates structured code	Generates structured code
Explanation	Provides detailed explanations	Provides explanations
Debugging	Identifies programming errors	Suggests corrections
Optimization	Suggests code improvements	Suggests alternative code
Unit testing	Generates test cases	Generates test cases

## 10. MANUAL CODING VS AI-ASSISTED CODING
Criteria	Manual Coding	AI-Assisted Coding
Code generation	Written manually	Generated using AI
Development time	Takes more time	Saves time
Debugging	Errors identified manually	AI suggests corrections
Optimization	Requires programming knowledge	AI suggests improvements
Unit testing	Written manually	AI generates test cases
Learning	Improves coding skills	Helps understand concepts

## 11. CODE QUALITY ANALYSIS
The generated programs were analysed based on readability, correctness, efficiency and maintainability.
-**Readability**: Programs use simple syntax and meaningful variable names.
- **Correctness**: Programs perform currency conversion using exchange rates.
- **Efficiency**: The calculation uses simple multiplication.
- **Maintainability**: Functions make the code easier to modify.
- **Reliability**: Input validation and error handling improve reliability.
AI-generated code must be tested before practical implementation.

## CONCLUSION
AI-assisted programming helps developers generate code, identify errors and improve program efficiency. In this experiment, ChatGPT and Google Gemini were used to develop a Currency Converter application using Python, C and Java.

The experiment demonstrates that AI tools help in code generation, debugging and testing. However, the generated programs must be verified before implementation
# Result: The corresponding Prompt is executed successfully.
