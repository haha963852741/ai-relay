好的，这是 C# 九九乘法表代码，直接新建控制台程序粘贴运行即可：

```csharp
using System;

class Program
{
    static void Main()
    {
        for (int i = 1; i <= 9; i++)
        {
            for (int j = 1; j <= i; j++)
            {
                Console.Write($"{j}x{i}={i * j}\t");
            }
            Console.WriteLine();
        }
    }
}
```

运行效果（左下三角）：

1x1=1
1x2=2  2x2=4
1x3=3  2x3=6  3x3=9
……
1x9=9  2x9=18  3x9=27  4x9=36  5x9=45  6x9=54  7x9=63  8x9=72  9x9=81

说明：外层循环 i 是行（被乘数），内层 j <= i 只打印下三角；想打印完整 9x9 方阵，把内层改成 j <= 9 即可。
