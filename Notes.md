OOP

Open Closed Principle
Single Responsibility Principle


when designing a function what should be kept in mind ? 
	Functions should either do something or answer something, but not both



Programming Concepts 	

	Structured programming
	Aspect Oriented Programming
	Component Oriented Programming

	Race condition
	Race condition in a multi threaded environment
	What is a race condition? How do you detect them? How do you handle them? And finally, how do you prevent them from occurring?
		http://stackoverflow.com/questions/34510/what-is-a-race-condition

	Checked exceptions vs unchecked exceptions
		What price? The price of checked exceptions is an Open/Closed Principle1 violation.
		The net result is a cascade of changes that work their way from the lowest levels of the software to the highest! Encapsulation is broken because all functions in the path of a throw must know about details of that low-level exception. Given that the purpose of exceptions is to allow you to handle errors at a distance, it is a shame that checked excep- tions break encapsulation in this way.
		Checked exceptions can sometimes be useful if you are writing a critical library: You must catch them. But in general application development the dependency costs outweigh the benefits.

	SPECIAL CASE PATTERN [Fowler]
		You create a class or configure an object so that it handles a special case for you. When you do, the client code doesn’t have to deal with exceptional behavior. That behavior is encapsulated in the special case object.

	BUILD-OPERATE-CHECK [for test cases]
		The first part builds up the test data, the second part operates on that test data, and the third part checks that the operation yielded the expected results.

	F.I.R.S.T
	
		Clean tests follow five other rules that form the above acronym:
		
		Fast Tests should be fast. They should run quickly. When tests run slow, you won’t want to run them frequently. If you don’t run them frequently, you won’t find problems early enough to fix them easily. You won’t feel as free to clean up the code. Eventually the code will begin to rot.
		
		Independent Tests should not depend on each other. One test should not set up the condi- tions for the next test. You should be able to run each test independently and run the tests in any order you like. When tests depend on each other, then the first one to fail causes a cas- cade of downstream failures, making diagnosis difficult and hiding downstream defects.
		
		Repeatable Tests should be repeatable in any environment. You should be able to run the tests in the production environment, in the QA environment, and on your laptop while riding home on the train without a network. If your tests aren’t repeatable in any environ- ment, then you’ll always have an excuse for why they fail. You’ll also find yourself unable to run the tests when the environment isn’t available.
		
		Self-Validating The tests should have a boolean output. Either they pass or fail. You should not have to read through a log file to tell whether the tests pass. You should not have to manually compare two different text files to see whether the tests pass. If the tests aren’t self-validating, then failure can become subjective and running the tests can require a long manual evaluation.
		
		Timely The tests need to be written in a timely fashion. Unit tests should be written just before the production code that makes them pass. If you write tests after the production code, then you may find the production code to be hard to test. You may decide that some production code is too hard to test. You may not design the production code to be testable.

	AOP

	AOP is sometimes confused with techniques used to implement it, such as method interception and “wrapping” through proxies. The real value of an AOP system is the ability to specify systemic behaviors in a concise and modular way

	Russian Doll

	Big Design Up Front - Wrong. Stops system from changing.

	Domain-Specific Languages (DSLs)

	Objects are abstractions of processing. Threads are abstractions of schedule.



Build
	
	Blue Green Deployment
		Blue-green deployment is a release technique that reduces downtime and risk by running two identical production environments called Blue and Green. At any time, only one of the environments is live, with the live environment serving all production traffic.



Best Practises

	Use Collections.emptyList() insted of returning emtpy or null lists
	Use SPECIAL CASE PATTERN where ever possible


Java

	Java proxies
		Using Java Reflection you create dynamic implementations of interfaces at runtime.
		To proxy classes, you have to use a byte-code manipulation library, such as CGLIB, ASM, or Javassist.

	How will you implement APO without Spring AOP, AspectJ or similar AOP libraties
		Will use Java Proxies and invocation handlers






TODO 

	Write some Learning Tests



TECHSTACK - [To learn]

	Kibana	
