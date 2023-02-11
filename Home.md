Welcome to the WinNet_RickleScript wiki!
RickleScript is a class to read the Winston blocks and process contracts written in RickleScript.


## block
## memory
## address
## header
## read
## readY
## readZ
## readXX
## readYX
## readZX
## readXY
## readYY
## readZY
## readXZ
## readYZ
## readZZ
## end
## space
## repeat
## add
## subtract
## multiply
## divide
## not
## and
## xor
## or
## nor
## loop
## compile



Example Contract
```RickleScript.v1
address('0x')
header(['010','001','WIN','STO','N0W','INS'])
read(0,2,[0,1,2])
read(0,3,[0,1,2])
read(0,4,0)
end
space
read(0,4,3)
read(0,5,[1,2,3])
end
compile()
```