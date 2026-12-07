# Day 1 – Blue Team Portfolio

## Part 5: Teach-Back

### 1. Which IP looks malicious, and what evidence supports that?

203.0.113.5 looks suspicious because it generated five failed SSH login attempts. It repeatedly attempted authentication using usernames such as root and admin. This pattern is consistent with possible SSH brute-force activity.

### 2. What does sort do before uniq -c, and what happens if you skip it?

sort arranges identical IP addresses next to each other. uniq -c counts consecutive duplicate entries. Without sort, duplicate IPs may be separated, resulting in incorrect individual counts.

### 3. Why did the attacker try the usernames root and admin?

Root and admin are common administrative usernames. Attackers often target these accounts because they may provide elevated privileges if successfully compromised.

## Pipeline Output

5 203.0.113.5  
1 192.0.2.77

## Errors Encountered

No errors during the SSH log analysis exercise.
