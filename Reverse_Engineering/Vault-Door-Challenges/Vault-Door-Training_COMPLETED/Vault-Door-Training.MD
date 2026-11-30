# Vault-Door-Training — Reverse Engineering [EASY]

> Flag: academy{w4rm1ng_Up_w1tH_jAv4_69bd4dc7adf}

## 1. Analysis

The challenge provided me only one file. Specifically, the java source code below:

```java
import java.util.*;

class VaultDoorTraining {
    public static void main(String args[]) {
        VaultDoorTraining vaultDoor = new VaultDoorTraining();
        Scanner scanner = new Scanner(System.in); 
        System.out.print("Enter vault password: ");
        String userInput = scanner.next();
        String input = userInput.substring("academy{".length(),userInput.length()-1);
        if (vaultDoor.checkPassword(input)) {
            System.out.println("Access granted.");
        } else {
            System.out.println("Access denied!");
        }
   }

    public boolean checkPassword(String password) {
        return password.equals("w4rm1ng_Up_w1tH_jAv4_69bd4dc7adf");
    }
}

```

The source code composes of 2 functions. `main` accepts the user's input and in a string variable `userInput`, and filters the the string "academy{" and its last character out, and stores it in another string `input`.

It then proceeds with an if-else statement that calls the boolean function `checkPassword` and passes the `input` string to it. 

The function then accepts the argument into its local string `password` and returns a boolean expression after it uses `.equals` to compare the `password` to a hardcoded string `"w4rm1ng_Up_w1tH_jAv4_69bd4dc7adf"`.

After returning to `main`, if the bool is true the access is granted, else it's denied.

## 2. Script and Explanation
```bash
python3 -c 'print("academy{" + "w4rm1ng_Up_w1tH_jAv4_69bd4dc7adf" + "}")'
```

Although a script was unecessary to find the flag, I still wanted to practice woth scripts and the one above is what i researched online for the flag to be returned in the format its intended.


## 3. Learning
1. Hardcoded secrets in source code are the easiest bug to find.
2. Read the code around the check, not just the check.
3. I learned to use a simple python script to save the flag.
