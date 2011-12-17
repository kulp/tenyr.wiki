The Tenor assembly language is algebraic, rather than mnemonic like most common assembly languages : it doesn't use keywords like `mov` or `xor` to signal operations to the [[assembler]]. Examples will clarify :

    _start:
        b <- 10         // set up loop constraint
        // comments can appear anywhere on a line
        d <- $-5        // load multiplier
    top:
        b <- b - 1      // decrement loop variable
        c <- b > a      // compare b to 0
        c <- c & d
        p <- p + c + 1  // jump back
    done:
        illegal

The operation "load the immediate value 10 into register B" is effected with `b <- 10`.

## Syntax
All operations in Tenor have basically two major forms :

1. Z arrow X op Y + I
2. Z <- I

where `arrow` is `<-` or `->` ; op is one of the supported [operations](#operations) ; Z, X, and Y are named registers ; and I is an immediate value. Dereferencing (using the value as a pointer into memory, and retrieving or storing through that pointer) is also possible ; form 1 can dereference either side of the arrow, or both. For example, using real register names this time :

     b  <-  c + d + 1   # load b with the value c+d+1
     b  <- [c + d + 1]  # load b with the value at address c+d+1
    [b] <-  c + d + 1   # store to address b the value c+d+1
    [b] <- [c + d + 1]  # store to address b the value at address c+d+1

and when the right-hand side is dereferenced, the arrows can be reversed :

     b  -> [c + d + 1]  # store b to address c+d+1
    [b] -> [c + d + 1]  # store to address c+d+1 the value at address b

## Operations <a name="wiki-operations"></a>

Currently the following operations are supported. These operations have not yet been finalised, since some of them are not as friendly to [[synthesis]]. Operations that are guaranteed to remain appear in bold font.


* X |  Y : **bitwise or**
* X &  Y : **bitwise and**
* X +  Y : **add**
* X *  Y : **multiply**
* X %  Y : modulus
* X << Y : **shift left**
* X <= Y : compare less than or equal
* X == Y : compare equal
* X ~| Y : bitwise nor
* X ~& Y : bitwise nand
* X ^  Y : bitwise xor
* X +- Y : add two's complement
* X ^~ Y : xor ones' complement
* X >> Y : shift right logical
* X >  Y : **compare greater than**
* X <> Y : compare not equal
