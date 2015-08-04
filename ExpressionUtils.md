#Motivation
LINQ is a great feature of C# that allows to build dynamic queries in efficient way. It's has a great and easy-to-use facade and not trivial internal. Unfortunatelly, sometimes divinng into Expression<> magic is inescapable. Expression class helps to handle such cases.

#How to use
It is implemented as a static class with set of stateless methods. The sample are simplified and in ususally in such cases it is prefferable to use standart LINQ features.
```C#
            Expression<Func<Helper, bool>> firstCondition = x => x.Value == 5;
            Expression<Func<Helper, bool>> secondCondition = y => y.Value2 == 0;
            // select items where h.Value==5 && h.Value2==0
            var and = ExpressionUtils.And(firstCondition, secondCondition);
            var result = data.AsQueryable().Where(and).ToArray();
//...
            Expression<Func<Helper, bool>> firstCondition = x => x.Value == 5;
            Expression<Func<Helper, bool>> secondCondition = y => y.Value == 7;
            // select items where h.Value==5 || h.Value==7
            var or = ExpressionUtils.Or(firstCondition, secondCondition); 
            var result = data.AsQueryable().Where(or).ToArray();
            var ar = new[] { new Helper { Value = 1 }, new Helper { Value = 2 }, new Helper { Value = 3 } };
///....
            var i = ExpressionUtils.GetMemberInfo<Helper, int>(h=>h.Value);
            //selects items where where h.Value==2
            var e = ExpressionUtils.GetWhereEqualExpression<Helper>(i, 2); 
            var res = ar.AsQueryable().Where(e).ToArray();

```