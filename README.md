# day2_coding_loops_python.py

1. longest login streak ?

logins=[1,1,0,1,1,1,0,1]
current_streak=0
longest_streak=0
for days in logins:
    if days == 1:
        current_streak += 1
        if current_streak > longest_streak:
            longest_streak = current_streak
    else: 
     current_streak=0
print("longest_streak=",longest_streak)            



# 2. password strength checker ?

password="Abc123X"
upper=0
lower=0
digits=0
for char in password:
    if 'A' <= char <= 'Z':
        upper+=1
    elif 'a' <= char <= 'z':
        lower+=1
    elif '0' <= char <= '9':
       digits+=1
print("upper case letter:",upper)
print("lower case letters:",lower)
print("digits:",digits)   
print("strong password")               
        
        
# 3. Warehouse Stock Alert ?

stock=[25,5,0,18,3,40]
count=0
for product in stock:
    if product == 0:
        continue
    if product<10:
     count+=1
print("products to restock=",count)    
                
                
# 4. Bus Seat Occupancy ?

seats=[1,0,1,1,0,0,1]

occupied=0
empty=0

i=0
total=len(seats)

while i<total:
    if seats[i] == 1:
        occupied += 1
    else:
        empty += 1
    i += 1
    
occupancy=(occupied/total)*100

print("occupied:",occupied)
print("empty:",empty)
print("occupancy:",occupancy)   



# 5. consecutive Failures Detector ?

results=['P','P','F','F','F','P']
count=0
for result in results:
    if result == 'F':
        count+=1
print("fail:",count) 
print("3 consecutive failures found")        
     
     
# 6. product return analysis ?
orders=[500,800,-500,1000,-800]
sales=0
returns=0
revenue=0
for num in orders:
    if num > 0:
        sales += num
    if num <0:
        returns += - num
    else:
        returns += num

revenue = sales - returns

print("Sales:", sales)
print("Returns:", returns)
print("Revenue:", revenue)


# 7. Mobile data usage tracker ?
usage = [450, 600, 700, 550]
limit = 2000

total = 0
i = 0

while i < len(usage):
    total += usage[i]

    if total > limit:
        print("Limit exceeded on day", i + 1)
        break

    i += 1

print("Total usage =", total)


# 8. voting machine result ?

votes=['A','B','A','C','A','B','A']
A=0
B=0
C=0
for candidate in votes:
    if candidate=='A':
        A+=1
    elif candidate=='B':
        B+=1
    elif candidate=='C':
        C+=1
else:
 print("A=",A)
print("B=",B)       
print("C=",C)
print("winner",A)



# 9. parking lot management ?
 
vehicles=['C','B','C','T','B','C']

cars=0
bikes=0
trucks=0

for vehicle in vehicles:
    if vehicle =='C':
        cars+=1
    elif vehicle == 'B':
        bikes+=1
    elif vehicle == 'T':
        trucks+=1

print("cars:", cars)
print("bikes:", bikes)
print("trucks:", trucks)



# 10. number sequence analyzer ?

numbers=[12,5,8,21,14,7]
even=0
odd=0
largest=numbers[0]
smallest=numbers[0]
for num in numbers:
    if num%2==0:
        even+=1
    else:
        odd+=1
    if num > largest:
        largest=num
        if num < smallest:
            smallest=num
print("even:",even)
print("odd:",odd)
print("largest:",largest)
print("smallest:",smallest)
        
        
