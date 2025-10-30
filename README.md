import java.util.*;
import java.util.stream.*;
import java.util.Comparator;

class Employee {
    String name;
    int age;
    double salary;

    Employee(String name, int age, double salary) {
        this.name = name;
        this.age = age;
        this.salary = salary;
    }

    @Override
    public String toString() {
        return name + " (Age: " + age + ", Salary: " + salary + ")";
    }
}

class Student {
    String name;
    double marks;

    Student(String name, double marks) {
        this.name = name;
        this.marks = marks;
    }

    @Override
    public String toString() {
        return name + " - " + marks + "%";
    }
}

class Product {
    String name;
    double price;
    String category;

    Product(String name, double price, String category) {
        this.name = name;
        this.price = price;
        this.category = category;
    }

    @Override
    public String toString() {
        return name + " (" + category + ") - $" + price;
    }
}

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("=== Lambda and Stream Operations ===");
        System.out.println("1. Sort Employees (Lambda)");
        System.out.println("2. Filter & Sort Students (Streams)");
        System.out.println("3. Product Dataset Analysis (Streams)");
        System.out.print("Enter choice: ");
        int choice = sc.nextInt();
        sc.nextLine();

        switch (choice) {
            case 1:
                sortEmployees();
                break;
            case 2:
                filterAndSortStudents();
                break;
            case 3:
                productDatasetOperations();
                break;
            default:
                System.out.println("Invalid choice!");
        }

        sc.close();
    }

    // ============================
    // Part (a): Sorting Employees
    // ============================
    static void sortEmployees() {
        List<Employee> employees = Arrays.asList(
            new Employee("Chhavi", 23, 50000),
            new Employee("Amit", 30, 70000),
            new Employee("Priya", 25, 55000),
            new Employee("Rahul", 28, 60000)
        );

        System.out.println("\nOriginal List:");
        employees.forEach(System.out::println);

        System.out.println("\nSorted by Name (Alphabetically):");
        employees.stream()
                 .sorted((e1, e2) -> e1.name.compareTo(e2.name))
                 .forEach(System.out::println);

        System.out.println("\nSorted by Age (Ascending):");
        employees.stream()
                 .sorted((e1, e2) -> Integer.compare(e1.age, e2.age))
                 .forEach(System.out::println);

        System.out.println("\nSorted by Salary (Descending):");
        employees.stream()
                 .sorted((e1, e2) -> Double.compare(e2.salary, e1.salary))
                 .forEach(System.out::println);
    }

    // =======================================
    // Part (b): Filter & Sort Students Stream
    // =======================================
    static void filterAndSortStudents() {
        List<Student> students = Arrays.asList(
            new Student("Chhavi", 82),
            new Student("Amit", 68),
            new Student("Priya", 90),
            new Student("Rahul", 74),
            new Student("Neha", 95)
        );

        System.out.println("\nStudents Scoring Above 75% (Sorted by Marks):");
        students.stream()
                .filter(s -> s.marks > 75)
                .sorted(Comparator.comparingDouble(s -> s.marks))
                .forEach(s -> System.out.println(s.name + " - " + s.marks + "%"));
    }

    // ================================================
    // Part (c): Product Dataset - Stream Operations
    // ================================================
    static void productDatasetOperations() {
        List<Product> products = Arrays.asList(
            new Product("Laptop", 85000, "Electronics"),
            new Product("Phone", 60000, "Electronics"),
            new Product("TV", 75000, "Electronics"),
            new Product("Shoes", 4000, "Fashion"),
            new Product("Shirt", 2000, "Fashion"),
            new Product("Watch", 5000, "Fashion"),
            new Product("Mixer", 3000, "Home"),
            new Product("Iron", 2500, "Home")
        );

        // Group products by category
        System.out.println("\nProducts Grouped by Category:");
        Map<String, List<Product>> grouped = products.stream()
                .collect(Collectors.groupingBy(p -> p.category));
        grouped.forEach((cat, list) -> {
            System.out.println("\nCategory: " + cat);
            list.forEach(System.out::println);
        });

        // Most expensive product in each category
        System.out.println("\nMost Expensive Product in Each Category:");
        Map<String, Optional<Product>> maxPriceByCategory = products.stream()
                .collect(Collectors.groupingBy(
                        p -> p.category,
                        Collectors.maxBy(Comparator.comparingDouble(p -> p.price))
                ));
        maxPriceByCategory.forEach((cat, prod) ->
            System.out.println(cat + " -> " + prod.get().name + " ($" + prod.get().price + ")")
        );

        // Average price of all products
        double avgPrice = products.stream()
                .collect(Collectors.averagingDouble(p -> p.price));
        System.out.println("\nAverage Price of All Products: ₹" + avgPrice);
    }
}
