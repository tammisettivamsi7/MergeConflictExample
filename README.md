# MergeConflictExample
Here’s a simple Java program and a merge conflict example:

Original file: Hello.java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}

Scenario:

Two developers create branches from main.
Developer A (feature-a):
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello World");
        System.out.println("Feature A");
    }
}

Commit: Add Feature A message

Developer B (feature-b):
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello World");
        System.out.println("Feature B");
    }
}

Commit: Add Feature B message

Now, Developer A tries to merge feature-b into feature-a:
git checkout feature-a
git merge feature-b

Resulting merge conflict in Hello.java:
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello World");
<<<<<<< HEAD
        System.out.println("Feature A");
=======
        System.out.println("Feature B");
>>>>>>> feature-b
    }
}

How to resolve:
Edit the file to keep both features or choose one:
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello World");
        System.out.println("Feature A");
        System.out.println("Feature B");
    }
}
Then run:

git add Hello.java
git commit -m "Resolve merge conflict: add both Feature A and Feature B"
Summary:

Git marks the conflicting lines.
You manually edit to resolve.
Add and commit the resolved file.
Your merge conflict is now fixed!
