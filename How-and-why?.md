TL;DR:
Reflection.Emit FTW! Fairly easy to use and suprisingly fast. 

The long version:

The other week I was reading up on some random JavaScript library. It contained a "Chain" method wich took an object (any object) and returned a chainable version of said object.
This is really easy to do in JavaScript since it is a loosely typed language. Just replace the method with a new method and you're done. 

I started thinking about how you could do this in C# which, as we know, is a strongly typed language. During my experimentation I put together six proof of concepts that all had
their pros and cons. To test performance I used a simple for-loop running 1 million times creating a chained object in each iteration and calling some methods on it.

The class I was using in my POCs was the following:

```csharp
public class Asdf
{
	private readonly string _myString;

	public int SomeMethodCount { get; set; }
	public int SomeOtherMethodCount { get; set; }

	public int ParameterMethodWithOneParameterCount { get; set; }

	public int ParameterMethodWithTwoParametersCount { get; set; }

	public Asdf(string myString = "Hello world")
	{
		_myString = myString;
	}

	public void SomeMethod()
	{
		SomeMethodCount++;
	}

	public void SomeOtherMethod()
	{
		SomeOtherMethodCount++;
	}

	public void ParameterMethod(string value)
	{
		ParameterMethodWithOneParameterCount++;
	}

	public void ParameterMethod(string value, int otherValue)
	{
		ParameterMethodWithTwoParametersCount++;
	}

	public string GetMyString()
	{
		return _myString;
	}
}
```

## ExpandoObject

This would be the first and easiest implementation. Simply create an ExpandoObject and add the methods to it.

```csharp
var asdf = new Asdf("Hello world!");
dynamic chainableAsdf = new ExpandoObject();
chainableAsdf.SomeMethod = new Func<ExpandoObject>(() =>
{
	asdf.SomeMethod();
	return chainableAsdf;
});
```

Pros:
* Easy to implement
* Very much like the original object

Cons:
* No intellisense at all

## Reflection

Using the name of the method to call it and providing arguments as an object array.

```csharp
var myString = new Asdf().Chain(nameof(Asdf.SomeMethod)).Chain(nameof(Asdf.SomeOtherMethod)).GetMyString();
```

Pros: Well... not that many. This is the one I liked the least.

Cons:
* Wierd syntax
* Must resolve everything with reflection which is fairly slow
* Magic strings in code

## Actions

Basically this would add a `Chain` method to all objects that took an Action<T> returning `this`.

```csharp
var myString = new Asdf().Chain(a => a.SomeMethod()).Chain(a => a.SomeOtherMethod()).GetMyString();
```

Pros:
* Easy to implement
* Easy to understand for the user of the library

Cons:
* Lots and lots of writing to make anything chainable

### The interface / object proxy approach

All the POCs below use the same idea. Create an interface which is chainable and then proxy the calls from this interface to the original object.
To get intellisense we would need to create an interface and then generate a class implementation of that interface. 

I decided to use interfaces that looked like the one below were `Value` is a special method returning the unchained value.

```csharp
interface IChainableAsdf
{
	IChainableAsdf SomeMethod();
	IChainableAsdf SomeOtherMethod();
	Asdf Value();
}
```

## NSubstitute

Using the mocking library NSubstitute I wanted to mock the interface class with a fake implementation.

```csharp
var myString = new Asdf().Chain<IChainableAsdf>().SomeMethod().SomeOtherMethod().GetMyString();
```

Pros:
* Easy to implement as I have used NSubstitute for a long time in unit tests

Cons:
* Painfully slow. So slow in fact that this version was scrapped before I even completed it. 1 million iterations took more than 2 minutes.

## CodeDom

CodeDom is a part of the .NET framework were you can generate code dynamically (C# code) and then compile it to an assembly. 

```csharp
var myString = new Asdf().Chain<IChainableAsdf>().SomeMethod().SomeOtherMethod().GetMyString();
```

Pros:
* Good interface! Very close to the original object.
* Decently fast (1 million iterations took about 1.7 seconds)

Cons:
* Hard to maintain. Requires that I use a StringBuilder to build the source code or that I use very verbose code. Also the CodeDom namespace is not very well documented.
* Even with "in memory" compilation it compiles an assembly on disk in a temp folder
* Requires full trust

## Reflection.Emit

The Reflection.Emit namespace lets you create dynamic types and add functionality to them using IL op codes. This might seem scary at first but isn't really that hard to understand.

```csharp
var myString = new Asdf().Chain<IChainableAsdf>().SomeMethod().SomeOtherMethod().GetMyString();
```

Pros:
* Good interface! Very close to the original object.
* Slightly faster than CodeDom (1 million iterations took about 1.5 seconds)
* Does not require full trust

Cons:
* The code breaks if the IL of .NET changes. This is not very likely to happen.