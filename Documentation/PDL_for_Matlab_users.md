If you are a MATLAB user, this page is for you. It explains the key differences between MATLAB and PDL to help you get going as quickly as possible. 

**This document is not a tutorial**. For that, go to the PDL [Quick Start guide](http://pdl.sourceforge.net/PDLdocs/Impatient.html). This document **complements** the Quick Start guide, as it highlights the differences between MATLAB and PDL. 

[[_TOC_]]

# Perl

The key difference between MATLAB and PDL is **PERL**. 

Perl is a general purpose programming language with thousands of modules freely available on the web. PDL is an extension of Perl. This gives PDL programs access to more features than most numerical tools can dream of. 

Perl itself has excellent documentation at http://perldoc.perl.org. Or use the command **perldoc perl**. 

To search through Perl modules, go to http://www.cpan.org 

# Language Syntax

## Arrays and Matrices

Like MATLAB, PDL is an array-based numerical programming language. This section covers the basic array syntax. 

**The shell**

    Run the **perldl** command to start the PDL interactive shell. 

**Variables**

    In Perl, variables always start with the '$' sign. 
    
     value  = 42      MATLAB
     $value = 42      PDL
    

**Array**

    Use the "pdl" constructor to create a new PDL object. 
    
     v  = [1,2,3,4]      MATLAB
     $v = pdl [1,2,3,4]  PDL
    

**Matrix**
    
     A  =      [ 1,2,3  ;  3,4,5 ]   MATLAB
     $A = pdl [ [1,2,3] , [3,4,5] ]  PDL
    

  
**Display a matrix**
    
     disp(A)   MATLAB
     
     print $A  PDL
     p $A      PDL
    

## Matrix Operations

**Matrix multiplication**
    
     A * B     MATLAB
     $A x $B   PDL
    

**Component-wise multiplication**
    
     A .* B    MATLAB
     $A * $B   PDL
    

**Transpose**
    
     A'              MATLAB
     transpose $A    PDL
    

## Mathematical Functions

**Create a matrix of zeros**
    
     A = zeros(5)      MATLAB
     $A = zeros 5,5    PDL
    

**Create a matrix of ones**
    
     A = ones(5)       MATLAB
     $A = ones 5,5     PDL
    

**Create a random matrix**
    
     A = rand(5)       MATLAB
     $A = random 5,5   PDL
    

**Average of a matrix along one dimension**
    
     mean(A)           MATLAB
     average $A        PDL
    

**Average of all elements in a matrix**
    
      mean(A(:))       MATLAB
      avg $A           PDL
    

**Sum of a matrix along one dimension**
    
      sum(A)           MATLAB
      sumover $A       PDL
    

**Sum of all elements in a matrix**
    
      sum(A(:))        MATLAB
      sum $A           PDL
    

**Maximum of a matrix along one dimension**
    
      max(A)           MATLAB
      maximum $A       PDL
    

**Maximum of all elements in a matrix**
    
      max(A(:))        MATLAB
      max $A           PDL
    

**Minimum of a matrix along one dimension**
    
      min(A)           MATLAB
      minimum $A       PDL
    

**Minimum of all elements in a matrix**
    
      min(A(:))        MATLAB
      min $A           PDL
    

**Generate linearly spaced vector**
    
      linspace(a,b,n)           MATLAB
      zeroes(n)-&gt;xlinvals(a,b)  PDL
    

**Trig functions: sin, cos, tan, asin, acos, atan**

    Same in both languages. 

**Exponential and Log: exp, log, log10**

    Same in both languages. 

## Matrix dimensions

**Dimension sizes**
    
     size(A)      MATLAB
     shape $A     PDL      (see also dims $A which returns a perl list/array)
    

**Number of dimensions**
    
     ndims(A)     MATLAB
     ndims $A     PDL
    

**Number of elements**
    
     numel(A)     MATLAB
     nelem $A     PDL
    

## Conditionals

A standard conditional ("if-statement") in Perl behaves like the one in MATLAB, with a more C-like syntax: 
    
     % MATLAB conditional
      if value &gt; MAX
         disp("Value too large")
      elseif value 
    
