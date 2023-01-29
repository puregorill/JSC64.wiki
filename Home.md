Welcome to the JSC64 wiki!

# Quick start "hello world" tutorial

*** TODO ***

# Project progress

### 2023-01-25
The mathematical parser already works correctly for "dbytes" and the operators "+" and "-".  
It does some minor optimizations on the code.  The pattern "sta \_T0\_: lda \_T0\_" is deleted. \_T0\_ is a temporary variable for expression calculation. The result remains in the accumulator anyway and therefore does not have to be saved first and then reloaded.
### 2023-01-29
Added operators "<<" and ">>" for "dbytes". 
Added including "macro.asm" and "runtime.asm".