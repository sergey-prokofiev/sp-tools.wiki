#Motivation
Strings representation as byte areray is widely used everywhere. .NET provides general type converters functionality, but there is now the specific one. 
#How to use
```C#
public class MySettings : ConfigurationSection
{
		[ConfigurationProperty(BufferSecretKeyNodeName)]
		[TypeConverter(typeof(StringBytesArrayTypeConverter))]
		public byte[] BufferSecretKey
		{
			get
			{
				return base[BufferSecretKeyNodeName] as byte[];
			}
		}
}
```