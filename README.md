# soespace
Code for paper on Reducing the Space Used by the Sieve of Eratosthenes when Factoring

FILES
soe.h - sieve of Eratosthenes code
factorlist2.h - for storing prime divisors of each integer in a segment
cprimes.h - for storing a list of primes up to the square root using differences/gaps
rollsieve.h - code from Jon's LMS article on incremental sieves from 2015
*.cpp - main programs for testing and timing
run.* - output files
other *.h files - various utility files borrowed from other projects

TO COMPILE
g++ -O2 timesoe.cpp

this code was written for Linux

DOI link for paper:
https://doi.org/10.1016/j.ipl.2024.106537

MR link:
https://mathscinet.ams.org/mathscinet/search/publdoc.html?pg1=MR&s1=4815590

Arxiv link:
https://arxiv.org/abs/2406.09150
