#Motivation
.NEt Core provides [Compare method](https://msdn.microsoft.com/en-us/library/bsc2ak47(v=vs.110).aspx) in Object class to compare different objects. It is used in the framework classes (for example in Dictionaries) and has to be overrided for custom types. However it is not a trivial task - just visit msdn page referenced above. ComparableBase simplify overriding of this method.

#How to use
Just inherit your class from ComparableBase and implement abstract members.
```C#
	public class ComparableItem : ComparableBase<ComparableItem>
	{
		public ComparableItem(int i)
		{
			I = i;
		}
		public int I { get; private set; }
		protected override bool Equals(ComparableItem other)
		{
			return I == other.I;
		}

		protected override int GetHash()
		{
			return I.GetHashCode();
		}
	}

```