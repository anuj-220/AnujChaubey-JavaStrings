public class Animal {

    public static void main(String[] args) {

        // String variables
        String animal1 = "Dog";
        String animal2 = "Cat";

        // length()
        System.out.println("Length of animal1: " + animal1.length());

        // concat()
        System.out.println("Animals combined: " + animal1.concat(" & " + animal2));

        // toUpperCase()
        System.out.println("Uppercase animal1: " + animal1.toUpperCase());

        // toLowerCase()
        System.out.println("Lowercase animal2: " + animal2.toLowerCase());

        // substring()
        System.out.println("Substring of animal1: " + animal1.substring(0, 2));

        // equals()
        System.out.println("Are animals same? " + animal1.equals(animal2));

        // replace()
        System.out.println("Replace a with o in animal2: " + animal2.replace('a', 'o'));

        // charAt()
        System.out.println("First character of animal1: " + animal1.charAt(0));
    }
}
