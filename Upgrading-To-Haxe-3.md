
There are some subtle changes to the usage of Mockatoo in Haxe 3

### Static imports


Due to a limitations in Haxe 3.0 with `using` + `macro` on class references, developers should use static importing avoid explicit references to `Mockatoo.mock` and `Mockatoo.spy`.


In Haxe 2

	using mockatoo.Mockatoo;
	...
	var mock = SomeClass.mock();
	var spy SomeClass.spy();

In Haxe 3 the recommended approach is:

	import mockatoo.Mockatoo.*;
	using mockatoo.Mockatoo;
	...

	var mock = mock(SomeClass);
	var spy = spy(SomeClass);



### Matchers

The matcher helper methods in the Mockatoo class have been removed - (e.g. `anyString()`, `anyInt()`, `enumOf(SomeEnum)`) as they are no longer required when using static imports.


In Haxe 2:

	mock.someMethod(Mockatoo.anyString()).returns("foo");

With Haxe 3 refer to the Matcher enum value directly

	mock.someMethod(cast anyString).returns("foo");


>Note: As of Mockatoo 2.1, matchers need to be explicitly cast (as in the example above) to circumvent compiler type errors.

