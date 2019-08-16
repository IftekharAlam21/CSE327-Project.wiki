As we're using python we've come upon several testing tools for it. Two of them are -
# 1.PyTest:
***

## Advantages:

* In the Python testing community, before the arrival of pytest, developers included their tests inside large classes. However, a revolution was brought by pytest since it made possible to write test suites in a very compact manner than it was before.
* Other testing tools require the developer or tester to use a debugger or check the logs and detect where a certain value is coming from. Pytest helps you write test cases in a way that gives you the ability to store all values inside the test cases and finally inform you which value failed and which value is asserted.
* The tests are easier to write and understand since the boilerplate code is not needed that much.
* Fixtures are functions which you can use by adding an argument to your test function. Their job is to return values. In pytest, you can make them modular by using one fixture from another.Using multiple fixtures help you to cover all the parameter combinations without rewriting test cases.
* Developers of pytest released some useful plugins that make the framework extensible. For example, pytest-xdist can be used to execute parallel testing without using a different test runner. Unit tests can also be parameterized without duplicating any code.
* Provides developers with certain special routines that make test case writing simpler and less prone to errors. The code also becomes shorter and easily understandable.

## Disadvantages:

The fact that special routines are used by pytest means that you have to compromise with compatibility. You will be able to conveniently write test cases but you won’t be able to use those test cases with any other testing framework.