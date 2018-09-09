## :cloud: USAGE IN JAVA (:octocat: LINUX / MAC :octocat:)

### 1. Download the ZIP or clone the repository using

```bash
 git clone https://github.com/GauravWalia19/RAINBOW.git
```

### 2. Navigate to the download or cloning place folder(Open terminal and follow commands)

```bash
cd ~
cd Downloads
cd RAINBOW-master || cd RAINBOW
cd src/JAVA
bash java.sh
```

### 3. If U want to use in your code than create a file with extension of java (hello.java) there. Write the code given below:

*Terminal*

```bash
touch hello.java
```

*Open file hello.java in Text Editor and write code given below:*

```java
public class hello
{
    public static void main(String[] args)
    {
        rain obj = new rain();
        System.out.println(obj.BRED + "Hello World" + obj.RESET);

        rainbow ob = new rainbow();
        System.out.println(ob.getBRED("Hello World"));
    }
}
```

### 4. Compile and Run using commands:

```bash
javac hello.java
java hello
```