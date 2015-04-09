## Creating a form

Once Formation is enabled in your application then forms are easily created. The easiest (and default) way to create a form from an object is to add the following annotation to the class.

```java
@FormationInclude
```

Once this annotation is on the class, then Formation will find and scan the object, creating and caching it's form definition.

Here is an example of a simple object that has been annotated, along with the form that would be built:

```java
@FormationInclude
public class Person {
	private String name;
	private boolean isCalledFred;
	private int age;
	
	public String getName() {
		return name;
	}
	public void setName(String name) {
		this.name = name;
	}
	public boolean isCalledFred() {
		return isCalledFred;
	}
	public void setCalledFred(boolean isCalledFred) {
		this.isCalledFred = isCalledFred;
	}
	public int getAge() {
		return age;
	}
	public void setAge(int age) {
		this.age = age;
	}
}
``` 

