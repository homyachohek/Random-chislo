import random
numbers = (random.randint(1, 9))
numbers2 = int(input("Введите число от 1 до 9:"))
if numbers == numbers2:
    print("Вы победили!")
elif numbers > numbers2:
    print ("Моё число больше!")
elif numbers < numbers2:
    print ("Моё число меньше!")
