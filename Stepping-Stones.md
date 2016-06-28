T = int(input())

def checkblock(block_input):

	Throws = 0
	x = -2

	n = 0

	j = -1

	while n <= block_input:

	    if n != block_input:

	        Throws += 1

	        n = (Throws * 2) + j

	        x += 1

	        j += x + 1

	    elif block_input == n:

	        print ("Go On Bob " + str(Throws))

	        T = 0

	        break

	if n > block_input:

		print ("Better Luck Next Time")
    	
while T != 0:

	checkblock(int(input()))

	T -= 1