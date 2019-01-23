# Clean Code By Uncle Bob

Code quality measurement : WTF/minutes.

## Meaningful Names
1. Use Intention reveal names
2. If a name require comment, then the name does not reveal its intent. 
Ex:- int d // elapsedTime  vs int elapsedTimeInSeconds
Avoid Disinformation
If a group of account object is need.  accountsList vs accounts 
Use inconsistent spelling is disinformation.
Make Meaning full distincts.
Ex: If you have to name a variable  class which is  language keywords don’t name as klass
Product, ProductInfo, ProductData 
Info, Data
Noisy words are redundant Ex:- int employeeVariable;
getActiveAccount(); Which accounts? LoginAccounts, BankAccounts.
Use pronounceable names
genymdhms (generation date, year, month, day, hour, minute) -- NO
User searchable names.
WORK_DAYS_PER_WEEK vs 5.
Member Prefixes
m_EmployeeId -- NO. Just  use EmployeeId.
Avoid mental mapping
 Remember that r is the lower-cased version of the url
Class name
Classes and objects should have noun or noun phrase names like Customer, WikiPage, Account, and AddressParser. Avoid words like Manager, Processor, Data, or Info in the name of a class. A class name should not be a verb.
Method name
Methods should have verb or verb phrase names like postPayment, deletePage, or save. Accessors, mutators
Don’t Be Cute
Don’t tell little culture-dependent jokes like eatMyShorts() to mean abort()
Pick one word per concept
fetch, retrieve, and get as equivalent methods of different classes
Add meaningful context
State vs addressState
Clarity is king
Functions
Reveal it’s Intent.
Function name should be verb or verb phrase. 
Small	
Function should be small and second rule is it should be smaller than that.
Blocks and Indenting
Blocks within if else and while should be one line long and it might be function  call.
Don’t use more nesting. Indent level should not be more than two or three.
Do one thing
FUNCTIONS SHOULD DO ONE THING. THEY SHOULD DO IT WELL. THEY SHOULD DO IT ONLY.
Sections within function 
 Functions that do one thing cannot be reasonably divided into sections
One Level of Abstraction per Function
Reading code from top to bottom: The step down rule
Switch statement
Bury the switch statement in abstract factory. 
General rule of switch appear only once, are to create polymorphic objects
Use Descriptive Names
You know you are working on clean code when each routine turns out to be pretty much what you expected
Don’t be afraid to spend time choosing a name.
Be consistent in your names
Function Arguments
No more than 3 arguments
includeSetupPage() is easier to understand than includeSetupPageInto(newPageContent)
Arguments are even harder from a testing point of view. Imagine the difficulty of writing all the test cases to ensure that all the various combinations of arguments work properly. If there are no arguments, this is trivial. --- 3! Combinations to test
If a function is going to transform its input argument, the transformation should appear as the return value. 
Flag arguments are ugly. 
Passing a boolean into a function is a truly terrible practice it violating single responsibility principle. It does one thing when it is true another when it is false.
monadic, dyadic, and Triadic.
One parameter, two parameter, three parameter.
When a function need two or more arguments then wrap them inside a class.
Circle makeCircle(double x, double y, double radius); 
Circle makeCircle(Point center, double radius);
Variable number of arguments then it’s argument list.
Function and Argument should form a verb-noun pair.
Have no side effects
If you must have a temporal coupling, you should make it clear in the name of the function
In general output arguments should be avoided
Command Query Separation
Functions should either do something or answer something, but not both
Ex: - public boolean set(String attribute, String value);. It one is doing both doing something and returning something it should be avoided.
Prefer Exceptions to Returning Error Codes
When you return an error code, you create the problem that the caller must deal with the error immediately
Extract Try/Catch Blocks. Try/catch blocks are ugly in their own right.
Extract try, catch blocks to it’s own functions.
Returning error codes usually implies that there is some class or enum in which all the error codes are defined. 
public enum Error { OK, INVALID, NO_SUCH, LOCKED, OUT_OF_RESOURCES, WAITING_FOR_EVENT; }
Don’t Repeat Yourself
Eliminate duplication from our source code
Structured Programming
single-entry, single-exit rule. There should only be one return statement in a function.

Master programmers think of systems as stories to be told rather than programs to be written.


Comments
Don’t comment bad code, rewrite it.
The proper use of comments is to compensate for our failure to express our self in code.
Comments are always failure. If you have to write comments think twice and express your intent in code.
The older a comment is, and the farther away it is from the code it describes. Programmers can’t realistically maintain them.
Code gets evolved over time. Refactored, renamed; but comments get orphaned. 
Truth can only be found in one place: the code. Only the code can truly tell you what it does. Not comments.
Comments Do Not Make Up for Bad Code
Clear and expressive code with few comments is far superior to cluttered and complex code with lots of comments.
Explain Yourself in Code
// Check to see if the employee is eligible for full benefits
 if ((employee.flags & HOURLY_FLAG) && (employee.age > 65)) 
Or this?
 if (employee.isEligibleForFullBenefits()
Good comments
Informative comments
// format matched kk:mm:ss EEE, MMM dd, yyyy Pattern timeMatcher = Pattern.compile( "\\d*:\\d*:\\d* \\w*, \\w* \\d*, \\d*");
Explanation of Intent
Clarification
Warning of Consequences
Sometimes it is useful to warn other programmers about certain consequences
TODO comments.
Amplification
A comment may be used to amplify the importance of something that may otherwise seem inconsequential.
Bad comments
Redundant. Explaining code in comments
Misleading Comments
Journal Comments -- We have source code history for this.
Noise Comments
Default constructor
/** The day of the month. */ private int dayOfMonth
Closing Brace Comments
} //catch
Nonlocal Information
Don’t offer systemwide information in the context of a local comment. 
 This function has no control over the port. * Port on which fitnesse would run. Defaults to 8082. * * @param fitnessePort */ public void setFitnessePort(int fitnessePort) { this.fitnessePort = fitnessePort; }
Too Much Information. Very lengthy comments
Function Headers 
Short functions don’t need much description. A well-chosen name for a small function that does one thing is usually better than a comment header. 
Don’t Use a Comment When You Can Use a Function or a Variable
Commented-Out Code -- DONT DO THIS
Others who see that commented-out code won’t have the courage to delete it. They’ll think it is there for a reason and is too important to delete
Formatting
Code formatting is about communication, and communication is the professional developer’s first order of business. 
Vertical Formatting - Min/Max 10/300
Vertical openness between concepts.
Horizontal formatting Max 120 Chars.
Horizontal Indentation.

Objects & Data structures 
Data Abstraction
Data/Object Anti-Symmetry
Objects exposes functions and abstracts data 
Data structures exposes data and have no meaning full functions.
Law of demeter 
Talk to friends not strangers.
Law of demeter says a f in class c should only call these
Functions of c.
Objects created by f
An object passed as argument to f.
Object held in an instance variable of c
NOT: Invoke method of object returned by any invoked function.
Train wreck should be avoided
final String outputDir = ctxt.getOptions().getScratchDir().getAbsolutePath();
Options opts = ctxt.getOptions(); File scratchDir = opts.getScratchDir(); final String outputDir = scratchDir.getAbsolutePath();
Error Handling
Use exceptions rather than return codes.
The problem with error code is it clutter the caller. Caller has to immediately check the code after the call. Sometime they may forget.
Throwing an exception will make caller code cleaner. It makes the code and exception handling separate and cleaner.  
No checked exceptions
Checked exceptions is declaring all possible exceptions a method can throw. It violates open close principle. Change in lower level will make all of it’s callers change it. So no checked exceptions.
Provide context to exception
Stack trace and intent message why this exception occured.
Define exceptions in terms of caller needs.
Wrap multiple exceptions as one and provide that.
Define the normal flow
Special case pattern. Define a special object to handle special the special case 
Don’t return null
Is a thing we do to invite error.
Caller has to do lot of null checks. It makes caller code messy.
Don’t pass null
Don’t pass null and if it happen then throw argument invalid exception.

Clean code is readable, but it must also be robust. These are not conflicting goals. We can write robust clean code if we see error handling as a separate concern, something that is viewable independently of our main logic. To the degree that we are able to do that, we can reason about it independently, and we can make great strides in the maintainability of our code.

Boundaries 
Using third party code. 
Don’t pass the third party code all over the place. Write a wrapper and expose only necessary interface.
They help to deliver more functionality in less time.
It’s  our responsibility to write tests for 3rd party code. It’s called learning tests.
Learning tests are precise experiments that helped increased understanding
Using code that doesn’t exist
Define you own interface and use it 
Once that interface is ready then implement adapter design pattern. 
Code at the boundaries needs clear separation and tests that define expectations. 
 It’s better to depend on something you control than on something you don’t control

TDD
Three laws of test driven development.
You will not write production code until you write a failed unit test.
Write sufficient failed test not compile failed.
Don’t write more then making tests pass.
Keep tests clean
 Having dirty tests is equivalent to, if not worse than, having no tests 
Tests must change when production code change. If the tests are dirty it’s hard to change.
The more tangle the test code the more time you will spend time fixing the tests than writing the unit tests.

Messy tests → Takes more time change when code changes → Hard to maintain tests → Ultimately abandon test suit → Without tests change in one place breaks in other places → Fear of making changes → rotten product →  Frustrated customer

Test code is just as important as production code

The higher the test coverage the lesser the fear.
Tests enables change

Clean test
Readability, Readability, Readability
Clarity, simplicity, density of expression
One assertion per test.
Single concept per test
Clean test has to be F.I.R.S.T
Fast
Independent
Repeatable
Self validating. True or false
Timely The tests need to be written in a timely fashion. Unit tests should be written just before the production code that makes them pass. If you write tests after the production code, then you may find the production code to be hard to test. You may decide that some production code is too hard to test. 
Class
Class should be small
It should have single responsibility.
Name of the class should describe what responsibilities it full fills.
SRP - Single responsibility principle  -- A class or module should have one and only one reason to change. 
Trying to identify responsibilities (reasons to change) often helps us recognize and create better abstractions in our code.

Cohesion
Classes should have a small number of instance variables
 A class in which each variable is used by each method is maximally cohesive. 
When cohesive is high variable and methods are co-dependent and hang together as a whole logic.
Class should be open for extension and close for modification.





 
