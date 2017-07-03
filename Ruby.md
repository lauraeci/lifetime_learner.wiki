Table of Contents:
* * * * *   Splats
* * * * *   Array formatting %w 




## Splats

When I first saw splats in Ruby code, I said to myself "NOOOOOOOOO, WHY??"

Did they not learn lessons from C++ on the problems of using symbols to generate functionality, especially the massive confusion that is created by the overloading of the '*' operator!  No, why?  

I have since come to accept and embrace the splat operator in Ruby.  Along with Keyword args as a way to make simpler interfaces after years of passing around function calls with long argument lists or ugly and confusing option hashes.

Found a good blog on Splats from Alex Castano

https://alexcastano.com/everything-about-ruby-splats/

    def class_string(*arr, **hash)    
          hash    
        .map { |css, bool| css if bool }    
        .compact    
        .concat(arr)    
        .map(&:to_s)    
        .join(" ")    
    end    

Alex found a bug in this method

    def splat_test(*array, **hash)    
      puts "array: #{array} ; hash: #{hash}"    
    end    

    splat_test(42, 'foo' => 'foo', baz: :baz, String => String, bar: :bar)
    # array: [42, {"foo"=>"foo", String=>String}] ; hash: {:baz=>:baz, :bar=>:bar}
    
Bazinga splat!
Bazinga splat!
And this is the reason why Alex wrote this post because the unexpected handling of hash and array grouped the arguments.

The simple *splat
The simple splat works with arrays.

Ruby splat with methods
One of the main uses of the splats is to receive an undefined number of arguments:

        def splat_arguments(*args)    
           args    
         end    

        splat_arguments(:linux, "ms", String)    
        => [:linux, "ms", String]    

        splat_arguments(linux: :cool, arch: :very_cool)    
        => [{:linux=>:cool, :arch=>:very_cool}]    

More complex examples:
It works with more arguments as well:

    def splat_more_arguments(a, *args, c)    
      puts "a #{a} ; args #{args} ; c #{c}"    
    end    

    splat_more_arguments(:archlinux, :elementaryos, :gentoo, :ubuntu, :centos)
    # a: archlinux ; args: [:elementaryos, :gentoo, :ubuntu] ; c: centos

    splat_more_arguments(:archlinux, :centos)
    # a: archlinux ; args: [] ; c centos

    splat_more_arguments(:archlinux, [:elementaryos, :gentoo], :ubuntu, :centos)
    # a: archlinux ; args: [[:elementaryos, :gentoo], :ubuntu] ; c: centos

    splat_more_arguments(:archlinux)
    # ArgumentError: wrong number of arguments (given 1, expected 2+)

You can avoid giving a name to the splat variable. This way you show your intention of not using those variables and it won’t be confused with a possible bug in the future:

    def anonymous_splat_arguments(first, *, last)    
      [first, last]    
    end    

    anonymous_splat_arguments(:archlinux, :elementaryos, :gentoo, :ubuntu, :centos)    
    => [:archlinux, :centos]    

    # Other interesting use    
    def inspected_method(*)    
      puts "before calling inspected_method"    
      super    
      puts "after calling inspected_method"    
    end    

Using splats with blocks
The previous points are also true for blocks:

    def block_splat    
      yield(:linux, "ms", String)    
    end    

    block_splat do |*args|    
      p args    
    end    
    # [:linux, "ms", String]    

    def splatted_block    
      distros = [:archlinux, :elementaryos, :gentoo, :ubuntu, :centos]    
      yield *distros    
    end    

    splatted_block do |best, better, good, common, secure|    
      puts "#{best}, #{better}, #{good}, #{common}, #{secure}"    
    end    
    # archlinux, elementaryos, gentoo, ubuntu, centos    

Array destructuring with splats
The simple splat can be used outside the method definitions and calls. It can be used in assignments in a very analogous way:

    distros = [:archlinux, :elementaryos, :gentoo, :centos, :ubuntu]    
    best, *rest, last = distros    
    puts "best: #{best} ; rest: #{rest} ; last: #{last}"    
    # first: archlinux ; rest: [:elementaryos, :gentoo, :centos] ; last: ubuntu    

Alex discovered Splat is not very performant technique. 

An astute reader may have realized that it is not exactly the same as using first and last methods, or [1], [2], [-1], [-2], etc. For example:

    first, *, last = [:a]    
    first    
    => :a    
    last    
    => nil    

    first = [:a].first    
    first    
    => :a    
    last = [:a].last    
    last    
    => :a    

Fact: first and last are not always the same that using splats!

Flatten arrays with splats

    distros = [:archlinux, :elementaryos, :gentoo, :centos, :ubuntu]    
    more_distros = [:debian, *distros, :fedora]    
    => [:debian, :archlinux, :elementaryos, :gentoo, :centos, :ubuntu, :fedora]    

Wrap in an array with splats
Last but not least, did you know splats can also replace the Array() method?

    Array("string")
    => ["string"]

    wrap = *"string"
    => ["string"]

    wrap = *1
    => [1]

    Array(nil)
    => []

    wrap = *nil
    => []

    var = "string"
    wrap = *var
    => ["string"]

    var = 1
    wrap = *var
    => [1]

    var = [1]
    wrap = *var
    => [1]

    var = nil
    wrap = *var
    => []


The double **splat operator in Ruby
Works with hashes but not in the way you might think.

Keyword arguments
This feature introduced in Ruby 2.0 is related to the double splat operator. You can define a method with keyword arguments, this means the parameters have a name. When you want to call a keyword argument method you have to name each argument:

    def keyword_arguments(key_a: :default_a, key_b: :default_b)
      [key_a, key_b]
    end

    keyword_arguments(key_a: :a, key_b: :b)
    => [:a, :b]

    keyword_arguments(key_b: :b, key_a: :a)
    => [:a, :b]

## Array formatting %w vs literal array

Why prefer %w(…) to a literal array? 

https://stackoverflow.com/questions/13038089/prefer-w-to-a-literal-array#13039446

I thought this was a really interesting discussion on how to interpret performance in Ruby:

Both are exactly the same thing. If there even was any performance difference, it could only be during parsing. There cannot possibly be any runtime performance difference, because both are the exact same thing. Since the entire file is parsed before the benchmark is even started, the entire benchmark is meaningless. You would need to use eval or load or something like that to delay the parsing until after the benchmark has started. – Jörg W Mittag Oct 23 '12 at 22:42 

...

@JörgWMittag ruby implementations are pretty simplistic. I'm not even sure whether mri does simple compile time constant expression evaluation. My point was that one couldn't assume that %w{} and [literals] would both compile to the same code and data without actually investigating. You repeatedly assert that they do but have not demonstrated it by posting pointers to the compiler code which makes it clear, or showing us a sample AST/bytecode output that demonstrates their equivalence. Belittling an attempt to investigate via benchmark without demonstrating your assertion is just annoying. 

The above conversation is an example of a big problem in Ruby, so many theoretical conversations like this where people make attempts to argue something without proving their case or use benchmarks that don't fully capture the problem.  Does the performance and behavior of difference semantic statements get altered when one attempts to study them?
