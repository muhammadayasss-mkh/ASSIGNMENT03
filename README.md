using System;
using System.Collections;

class Program
{
    static void Main()
    {
        ArrayList list = new ArrayList();

        list.Add(10);
        list.Add("Hello");
        list.Add(25.5);

        foreach (var item in list)
        {
            Console.WriteLine(item);
        }
    }
}

using System;
using System.Collections;

class Program
{
    static void Main()
    {
        Hashtable ht = new Hashtable();

        ht.Add(1, "Apple");
        ht.Add(2, "Banana");

        foreach (DictionaryEntry item in ht)
        {
            Console.WriteLine(item.Key + " : " + item.Value);
        }
    }

    using System;
using System.Collections;

class Program
{
    static void Main()
    {
        Stack stack = new Stack();

        stack.Push(1);
        stack.Push(2);
        stack.Push(3);

        Console.WriteLine("Removed: " + stack.Pop());

        foreach (var item in stack)
        {
            Console.WriteLine(item);
        }
    }
}
using System;
using System.Collections;

class Program
{
    static void Main()
    {
        Queue queue = new Queue();

        queue.Enqueue("A");
        queue.Enqueue("B");
        queue.Enqueue("C");

        Console.WriteLine("Removed: " + queue.Dequeue());

        foreach (var item in queue)
        {
            Console.WriteLine(item);
        }
    }
}
}
