using System;

namespace Sobaihi_Project_1_3
{

    public class Money
    {
        //Instantiate random number generator
        private readonly Random random = new Random();

        private ulong integer; 
        private ushort fraction;

        public ulong GetInteger() => this.integer; // TODO: AM1
        public ushort GetFraction() => this.fraction; // TODO: AM2

        public void DisplayToConsole() => Console.WriteLine($"{integer}.{fraction}"); // TODO: MD

        public void SetInteger(ulong value) => integer = value; // TODO: MS1
        public void SetFraction(ushort value) => fraction = value; // TODO: MS2

        public void SetNumber(ulong integer, ushort fraction) // TODO: MS3
        {
            this.integer = integer;
            this.fraction = fraction;
        }

        public Money() // TODO: C1
        {
            // In Random.Next(int min, int max) overload, min is inclusive, max is exclusive.
            this.integer = (ulong)random.Next(1, 112) - 4;
            this.fraction = (ushort)(random.Next(1, 156) * random.Next(3, 7));
        }

        public Money(ushort fraction) // TODO: C2
        {
            this.fraction = fraction;
            this.integer = (ulong) random.Next(6, 89);
        }
        public Money(ulong integer, ushort fraction) // TODO: C3
        {
            this.integer = integer;
            this.fraction = fraction;
        }

        public Money(Money money) // TODO: C4
        {
            this.integer = money.integer;
            this.fraction = money.fraction;
        }
        
      
    }
}
