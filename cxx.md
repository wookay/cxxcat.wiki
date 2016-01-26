```julia

julia> using Cxx

julia> cxx"""
       #include <iostream>
       class A {
         public:
           int num;
           A() {
             num = 5;
           }
           void show() {
             std::cout << "num: " << num << "\n";
           }
       };
       class B : public A {
         public:
           void add(int n) {
             num += n;
           }
       };
       """
true

julia> a = @cxxnew A()
(class A *) @0x00007fb6ad51f1c0


julia> b = @cxxnew B()
(class B *) @0x00007fb6ad75c3f0


julia> @cxx a->num
5

julia> @cxx b->num
5

julia> @cxx b->add(2)

julia> @cxx b->num
7

```