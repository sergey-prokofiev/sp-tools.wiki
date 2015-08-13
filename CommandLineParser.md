#Motivation
Command line parsing is a common tasks and each project create a new bicycle to solve it. So here is a one more simple bicyle that may be reused.
#How to use
Use ICommandLineParser and it's realization CommandLineParser.
```C#
            var commands = "a.exe --switch value1 --switch2 \"c:\\folder 1\\file1.txt\" -switch-3 value-3 --switch4 -switch5 ";
            var parser = new CommandLineParser();
            var result = parser.Parse(commands);
            Assert.AreEqual(result.Count, 5);
            Assert.AreEqual(result["switch"], "value1");
            Assert.AreEqual(result["switch2"], "\"c:\\folder 1\\file1.txt\"");
            Assert.AreEqual(result["switch-3"], "value-3");
            Assert.IsTrue(result.ContainsKey("switch4"));
            Assert.IsTrue(result.ContainsKey("switch5"));
```