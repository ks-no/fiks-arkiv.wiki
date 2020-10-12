```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApp1
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Angi lengde");
            string lestLengde = Console.ReadLine();
            double lengde = Convert.ToDouble(lestLengde);

            Console.WriteLine("Angi bredde");
            string lestBredde = Console.ReadLine();
            double bredde = Convert.ToDouble(lestBredde);
            double areal = lengde * bredde;

            Console.WriteLine("Areal " + areal.ToString());

            Console.ReadLine();
        }
    }
}
```
