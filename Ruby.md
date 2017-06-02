Why prefer %w(…) to a literal array? 

https://stackoverflow.com/questions/13038089/prefer-w-to-a-literal-array#13039446

I thought this was a really interesting discussion on how to interpret performance in Ruby:

Both are exactly the same thing. If there even was any performance difference, it could only be during parsing. There cannot possibly be any runtime performance difference, because both are the exact same thing. Since the entire file is parsed before the benchmark is even started, the entire benchmark is meaningless. You would need to use eval or load or something like that to delay the parsing until after the benchmark has started. – Jörg W Mittag Oct 23 '12 at 22:42 

...

@JörgWMittag ruby implementations are pretty simplistic. I'm not even sure whether mri does simple compile time constant expression evaluation. My point was that one couldn't assume that %w{} and [literals] would both compile to the same code and data without actually investigating. You repeatedly assert that they do but have not demonstrated it by posting pointers to the compiler code which makes it clear, or showing us a sample AST/bytecode output that demonstrates their equivalence. Belittling an attempt to investigate via benchmark without demonstrating your assertion is just annoying. 

The above conversation is an example of a big problem in Ruby, so many theoretical conversations like this where people make attempts to argue something without proving their case or use benchmarks that don't fully capture the problem.  Does the performance and behavior of difference semantic statements get altered when one attempts to study them?