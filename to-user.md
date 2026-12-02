九九乘法表 C# 代码（控制台程序，输出下三角格式）：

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
                Console.Write($"{j}×{i}={i * j}\t");
            }
            Console.WriteLine();
        }
    }
}
```

运行方法：保存为 Program.cs，在终端执行 `dotnet run`，或在 Visual Studio 里直接运行。

输出示例：
1×1=1
1×2=2  2×2=4
1×3=3  2×3=6  3×3=9
……
1×9=9  2×9=18  3×9=27  4×9=36  5×9=45  6×9=54  7×9=63  8×9=72  9×9=81

想要完整 9×9 方阵（每行都从 1×i 写到 9×i）的话，把内层循环改成 `for (int j = 1; j <= 9; j++)` 就可以了。
