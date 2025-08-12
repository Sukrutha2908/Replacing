value = [12, -5, 8, -3, 0, 10]

new_list = [x * 2 if x > 5 else 0 if x < 0 else x for x in value]

print(new_list)
