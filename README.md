SERVICEAPI

package com.example.restapi;

import com.sun.net.httpserver.HttpServer;

import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.net.InetSocketAddress;
import java.util.Arrays;
import java.util.concurrent.Executors;

public class ServiceTwo {
    private final int port;
    public ServiceTwo(int port) {
        this.port = port;
    }
    public void start() throws IOException {
        HttpServer server =HttpServer.create(new InetSocketAddress(port), 0);
        server.createContext("/sum", exchange -> {
            try (InputStream is = exchange.getRequestBody();
                 OutputStream os = exchange.getResponseBody()) {
                String data =new String(is.readAllBytes());

                long sum = Arrays.stream(data.replaceAll("[^0-9,-]","" ).split(","))
                        .filter(s-> !s.isEmpty())
                        .mapToLong(Long::parseLong)
                        .sum();

                byte[] response = String.valueOf(sum).getBytes();
                exchange.sendResponseHeaders(200,response.length);
                os.write(response);}});
        server.setExecutor(Executors.newVirtualThreadPerTaskExecutor());
        server.start();

            }
        }
        
      package com.example.restapi;

import com.sun.net.httpserver.HttpServer;

import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.net.InetSocketAddress;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.time.Duration;
import java.util.concurrent.Executors;

public class ServiceOne {
    private int port;
    private final String serviceTwo;
    private final HttpClient httpClient;

    public ServiceOne(int port, String serviceTwo) {
        this.port = port;
        this.serviceTwo = serviceTwo;
        this.httpClient = HttpClient.newBuilder().connectTimeout(Duration.ofSeconds(2)).build();
    }
    public void start() throws IOException {

        HttpServer server = HttpServer.create(new InetSocketAddress(port), 0);

        server.createContext("/calculate", exchange -> {
            try (InputStream is = exchange.getRequestBody();
                 OutputStream os = exchange.getResponseBody()) {

                HttpRequest request = HttpRequest.newBuilder(URI.create(serviceTwo + "/sum"))
                        .POST(HttpRequest.BodyPublishers.ofInputStream(() -> is))
                        .timeout(Duration.ofSeconds(3))
                        .build();

                HttpResponse response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
                byte[] finalResponse = ("totalSum" + response.body()).getBytes();
                exchange.sendResponseHeaders(200, finalResponse.length);
                os.write(finalResponse);

            } catch (Exception e) {
                exchange.sendResponseHeaders(500, 0);
            }
        });
        server.setExecutor(Executors.newVirtualThreadPerTaskExecutor());
        server.start();
    }}
    
    package com.example.restapi;

import java.io.IOException;

public class MainApplication {
    public static void main(String[] args) throws IOException {

        new ServiceTwo(8082).start();
        new ServiceOne(8081, "http://localhost:8082").start();
        System.out.println("Application started.");
    }
}



----------------------------
memoryleak
package org.example;

import java.io.BufferedOutputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.util.Random;

public class MemoryLeakDemo {

    public static void main(String[] args) {
        Random random = new Random();

        int size = 1024 * 1024;
        byte[] buffer = new byte[size];
        try (BufferedOutputStream bos = new BufferedOutputStream(new FileOutputStream("myFile.txt"))) {
            for (int i = 0; i < 10000; i++) {
                random.nextBytes(buffer);

                bos.write(buffer);
                System.out.println("Added block " + (i + 1));
                try {
                    Thread.sleep(10);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                    break;
                }
            }
            System.out.println("Finished adding data blocks.");
        } catch (IOException e) {
            System.out.println("MemoryLeakDemo.main" + e.getMessage());
        }
    }
}

---------------------
arrayexception
package org.example;

import java.util.Arrays;

public class IntegerArrayProcessor {
    public int sumOfIntegers(String[] numbers) throws ArrayProcessoorException {
        if (numbers == null) {
            throw new ArrayProcessoorException("can not be null");
        }
        try {
            return Arrays.stream(numbers).mapToInt(this::safetltParseInt)
                    .reduce(0, Math::addExact);
        } catch (ArithmeticException e) {
            throw new ArrayProcessoorException("integer overflow" + e);
        } catch (Exception e) {
            throw new ArrayProcessoorException("failed", e);
        }
    }

    private int safetltParseInt(String num) {
        if (num == null)  {
            return 0;
        }
        try {
            return Integer.parseInt(num.trim());
        } catch (NumberFormatException e) {
            System.out.printf("inavalid data \n", num);
            return 0;
        }
    }
}
---------------------------------
strategy pattern
package com.example;

import com.example.StringOperation;
import com.example.StringOperationEnum;

import java.util.Scanner;

public class StringUtilityApp {
    public static void main(String[] args) {
        // باز کردن اسکنر در بلاک try-with-resources برای جلوگیری از نشت حافظه
        try (Scanner scanner = new Scanner(System.in)) {
            System.out.println("Enter a string:");
            String input = scanner.nextLine();

            displayDynamicMenu();

            // برنامه‌نویسی تدافعی: جلوگیری از کرش کردن برنامه در صورت ورود حروف به جای عدد
            if (scanner.hasNextInt()) {
                int choice = scanner.nextInt();
                processChoice(choice, input);
            } else {
                System.out.println("Invalid input. Please enter a number.");
            }
        }
    }

    // ⭐ ترفند سنیور: ساخت منو به صورت داینامیک. 
    // اضافه کردن قابلیت جدید فقط با تغییر Enum انجام می‌شود و این متد دست نمی‌خورد.
    private static void displayDynamicMenu() {
        System.out.print("Choose operation: ");
        StringOperationEnum[] operations = StringOperationEnum.values();
        for (int i = 0; i < operations.length; i++) {
            System.out.printf("%d) %s ", (i + 1), operations[i].getDescription());
        }
        System.out.println();
    }

    private static void processChoice(int choice, String input) {
        StringOperationEnum[] operations = StringOperationEnum.values();

        // پیدا کردن استراتژی بر اساس ایندکس (بدون نیاز به filter و findFirst)
        if (choice > 0 && choice <= operations.length) {
            StringOperation operation = operations[choice - 1].getOperation();
            System.out.println(operation.operation(input));
        } else {
            System.out.println("Invalid choice");
        }
    }
    package com.example;

public enum StringOperationEnum {
    REVERSE("reverse", new ReversedOperation()),
    UPPER_CASE("uppercase", new UppercaseOperation()),
    COUNT_VOWELS("countVowels", new CountVowelsOperation());

    private final String description;
    private final StringOperation operation;
    

    StringOperationEnum(String description, StringOperation operation) {
        this.description = description;
        this.operation = operation;
    }

    public String getDescription() {
        return description;
    }

    public StringOperation getOperation() {
        return operation;
    }

}package com.example;

public class CountVowelsOperation implements StringOperation {
    @Override
    public String operation(String value) {
        long count = value.toLowerCase().chars()
                .filter(c -> c == 'a' || c == 'e' || c == 'i' || c == 'o' || c == 'u').count();
     return String.valueOf(count);
    }
}
-------------------
dependency injection
package com.example.di;

import java.lang.reflect.Constructor;
import java.lang.reflect.InvocationTargetException;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;

public class SimpleInjector {

    private final static Map<Class<?>, Class<?>> REGISTERY = new ConcurrentHashMap<>();

    static {
        REGISTERY.put(MessageService.class, EmailMessageService.class);
    }

    public static <T> T getInstance(Class<T> clazz) {
        return getInstance(clazz, new HashSet<>());
    }


    @SuppressWarnings("unchecked")
    public static <T> T getInstance(Class<T> clazz, Set<Class<?>> resolving) {
        Class<?> target = REGISTERY.getOrDefault(clazz, clazz);

        if (!resolving.add(target)) {
            throw new RuntimeException("" + target.getName());
        }

        try {
            Constructor<?> constructor = target.getConstructors()[0];
            Class<?>[] parmTypes = constructor.getParameterTypes();
            Object[] args = new Object[parmTypes.length];

            for (int i = 0; i < parmTypes.length; i++) {
                args[i] = getInstance(parmTypes[i], resolving);
            }

            T instance = (T) constructor.newInstance(args);
            resolving.remove(target);
            return instance;
        } catch (Exception e) {
            throw new RuntimeException("SimpleInjector.getInstance"+ target.getName(), e);
        }
    }
}
-------
dependencyinject
public class ServiceConsumer {
    

    private final Service service;

    public ServiceConsumer(Service service) {
        // ⭐ ترفند سنیور ۲: برنامه‌نویسی تدافعی (Fail-Fast)
        // در سیستم‌های بدون فریم‌ورک، باید مطمئن شویم کسی به اشتباه مقدار null تزریق نمی‌کند.
        this.service = Objects.requireNonNull(service, "Service dependency cannot be null");
    }

    public void process() {
        service.execute();
    }
}


Java

package com.example.di;

public class Main {
    public static void main(String[] args) {
      
        Service service = new ServiceImpl(); 
        
        ServiceConsumer consumer = new ServiceConsumer(service);
        consumer.process();
    }
}


}
  ----------------
  upgradabilityConfig
  package com.example.UpgradeabilityConfigurableApp;

import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Method;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import java.util.Objects;
import java.util.Properties;
import java.io.FileInputStream;
import java.io.IOException;
import java.util.ServiceLoader;

public class Main {
    public static void main(String[] args) {
        Properties config = new Properties();
        try (FileInputStream fis = new FileInputStream("config.properties")) {
            config.load(fis);
        } catch (IOException e) {
            System.out.println("Failed to load config.properties");
            return;
        }


        String version = config.getProperty("version");
        if (version == null) {
            System.out.println("No version specified in config");
            return;
        }

        ServiceLoader<VersionedConfigHandler> loader = ServiceLoader.load(VersionedConfigHandler.class);
        for (VersionedConfigHandler handler : loader) {
            if (handler.supportsVersion(version)) {
                handler.handle(config);
                return;
            }
        }


    }
}
  public interface VersionedConfigHandler {
    boolean supportsVersion(String version);
    void handle(Properties config);
}package com.example.UpgradeabilityConfigurableApp;

import java.util.Properties;

public class Version2ConfigHandler implements VersionedConfigHandler {
    @Override
    public boolean supportsVersion(String version) {
        return "2".equals(version);
    }

    @Override
    public void handle(Properties config) {
        System.out.println("Running version 2 logic");
        System.out.println("Welcome, " + config.getProperty("username"));
        System.out.println("Your role is: " + config.getProperty("role"));
    }
}package com.example.UpgradeabilityConfigurableApp;

import java.util.Properties;

public class Version1ConfigHandler implements VersionedConfigHandler {
    @Override
    public boolean supportsVersion(String version) {
        return "1".equals(version);
    }

    @Override
    public void handle(Properties config) {
        System.out.println("Running version 1 logic");
        System.out.println("Welcome, " + config.getProperty("username"));
    }
}

public class Version1ConfigHandler implements VersionedConfigHandler {
    @Override
    public boolean supportsVersion(String version) {
        return "1".equals(version);
    }

    @Override
    public void handle(Properties config) {
        System.out.println("Running version 1 logic");
        System.out.println("Welcome, " + config.getProperty("username"));
    }
}

public class Version1ConfigHandler implements VersionedConfigHandler {
    @Override
    public boolean supportsVersion(String version) {
        return "1".equals(version);
    }

    @Override
    public void handle(Properties config) {
        System.out.println("Running version 1 logic");
        System.out.println("Welcome, " + config.getProperty("username"));
    }
}

-------------------
troubleshooting app



public class TroubleshootingApp {
    
    public static void main(String[] args) {
     
        try (Scanner scanner = new Scanner(System.in)) {
            List<String> items = new ArrayList<>();

            System.out.println("Enter number of items:");
            
          
            if (!scanner.hasNextInt()) {
                System.err.println("Error: Invalid input. Expected an integer.");
                return;
            }
            int n = scanner.nextInt();
            scanner.nextLine(); // خالی کردن بافر

         
            for (int i = 0; i < n; i++) {
                System.out.println("Enter item " + (i + 1) + ":");
                items.add(scanner.nextLine()); // کد تمیزتر (بدون نیاز به متغیر اضافی)
            }

            System.out.println("All items in uppercase:");
           
            items.stream()
                 .map(String::toUpperCase)
                 .forEach(System.out::println);

           
            if (items.isEmpty()) {
                System.out.println("List is empty. Exiting...");
                return;
            }
            
            System.out.printf("Enter index to remove (0 to %d):%n", items.size() - 1);
            if (scanner.hasNextInt()) {
                int idx = scanner.nextInt();

              
                if (idx >= 0 && idx < items.size()) {
                    String removedItem = items.remove(idx);
                    System.out.println("Successfully removed: " + removedItem);
                } else {
                    System.err.println("Error: Index out of bounds.");
                }
            } else {
                System.err.println("Error: Invalid index format.");
            }

            System.out.println("Remaining items:");
           
            items.forEach(System.out::println);
        }
    }
}
---------
levergability
package com.example.leverageability;

public interface Product {
    
    // ۱. متدی که هر محصول جدید باید پسوند اختصاصی خودش را برای آن برگرداند
    String getSuffix();

    // ۲. منطق مشترک (Leveraged Logic) که در تمام محصولات ثابت است
    default String process(String input) {
        // برنامه‌نویسی تدافعی (Defensive Programming): مدیریت مقادیر نال یا خالی
        if (input == null || input.trim().isEmpty()) {
            return getSuffix();
        }
        
        String normalized = input.trim().toLowerCase();
        String reversed = new StringBuilder(normalized).reverse().toString();
        
        return reversed + getSuffix();
    }
}

-------------------------------
commandProcessor
package com.example;

import java.util.Map;
import java.util.Scanner;
import java.util.ServiceLoader;
import java.util.stream.Collectors;

public class CommandProcessor {
    public static void main(String[] args) {
        Map<String, Command> registry = ServiceLoader.load(Command.class)
                .stream()
                .map(ServiceLoader.Provider::get)
                .collect(Collectors.toMap(c -> c.getName().toLowerCase(), c -> c));

        try (Scanner scanner = new Scanner(System.in)) {
            System.out.println("System ready. Enter commands:");

            while (scanner.hasNextLine()) {
                String input = scanner.nextLine().trim();

                if (input.equalsIgnoreCase("exit")) {
                    System.out.println("Exiting...");
                    break;
                }
                if (input.isEmpty()) continue;

                // ⭐ برنامه‌نویسی تدافعی: جداسازی ایمن نام دستور و آرگومان‌ها
                // اسپلیت کردن رشته فقط به 2 بخش، جایگزین بسیار امن‌تر برای substring
                String[] parts = input.split(" ", 2);
                String cmdName = parts[0].toLowerCase();
                String argument = parts.length > 1 ? parts[1] : "";

                // یافتن و اجرای دستور (الگوی Command)
                Command command = registry.get(cmdName);
                if (command != null) {
                    command.processCommand(argument);
                } else {
                    System.err.println("Unknown command: " + cmdName);
                }
            }
        }
    }
}

-----
supportabilityconsoleapp
package com.example.SupportabilityConsoleApp;

import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import java.util.Scanner;
import java.util.logging.Level;
import java.util.logging.Logger;

public class Main {
    private static final List<String> operations = new ArrayList<>();
    private static final Logger logger = Logger.getLogger(Main.class.getName());


    public static void main(String[] args) {
        try (Scanner scanner = new Scanner(System.in)) {
            boolean running = true;

            while (running) {
                System.out.println("\nChoose operation: 1-Add 2-List 3-Remove 4-Exit");
                String input = scanner.nextLine().trim();

                // ⭐ استفاده از Switch Expression جاوا 21 (بسیار تمیزتر از if-else های تودرتو)
                switch (input) {
                    case "1" -> addOperation(scanner);
                    case "2" -> listOperations();
                    case "3" -> removeOperation(scanner);
                    case "4" -> {
                        logger.info("Application exited normally by user.");
                        System.out.println("Goodbye!");
                        running = false;
                    }
                    default -> {
                        // لاگ کردن رفتار اشتباه کاربر برای تیم پشتیبانی
                        logger.warning("Invalid menu option selected by user: [" + input + "]");
                        System.out.println("Invalid option. Please enter a number between 1 and 4.");
                    }
                }
            }
        } catch (Exception e) {
            // ⭐ ثبت بالاترین سطح خطا در صورت بروز مشکل غیرمنتظره و کرش کردن برنامه
            logger.log(Level.SEVERE, "Unexpected fatal error occurred in the application loop.", e);
        }
    }

    private static void addOperation(Scanner scanner) {
        System.out.println("Enter operation to add:");
        String op = scanner.nextLine().trim();

        if (op.isEmpty()) {
            logger.warning("User attempted to add an empty operation.");
            System.out.println("Operation cannot be empty!");
            return;
        }

        operations.add(op);
        logger.info("Operation added successfully: [" + op + "]");
        System.out.println("Added.");
    }

    private static void removeOperation(Scanner scanner) {
        System.out.println("Enter index to remove:");
        String input = scanner.nextLine().trim();

        try {
            int idx = Integer.parseInt(input);

            // ⭐ اعتبارسنجی دستی مرزها (Bounds Checking) به جای پرتاب شدن IndexOutOfBoundsException
            if (idx >= 0 && idx < operations.size()) {
                String removedOp = operations.remove(idx);
                logger.info("Operation removed at index " + idx + ": [" + removedOp + "]");
                System.out.println("Removed successfully.");
            } else {
                logger.warning("User provided out-of-bounds index: " + idx + ". Valid range: 0 to " + (operations.size() - 1));
                System.out.println("Error: Index out of range.");
            }
        } catch (NumberFormatException e) {
            // جلوگیری از کرش کردن برنامه در صورت ورود حروف به جای عدد
            logger.warning("Invalid numeric input for removal: [" + input + "]");
            System.out.println("Error: Please enter a valid number.");
        }
    }

    private static void listOperations() {
        logger.info("User requested to list operations. Current size: " + operations.size());

        if (operations.isEmpty()) {
            System.out.println("The list is empty.");
            return;
        }
        for (int i = 0; i < operations.size(); i++) {
            System.out.println(i + ": " + operations.get(i)); // UI برای کاربر
        }
    }
}

-----------
performanceTunningarrayprocessing


public class PerformanceTuningArrayProcessing {

    public static void main(String[] args) {
        int size = 10_000_000;
        
      
        int[] numbers = new int[size];
        Random random = new Random(42);
        for (int i = 0; i < size; i++) {
            numbers[i] = random.nextInt(1_000_000);
        }

        long start = System.currentTimeMillis();

      
        long sum = Arrays.stream(numbers)
                .parallel()
                .filter(PerformanceTuningArrayProcessing::isPrime)
                .asLongStream()
                .sum();

        long end = System.currentTimeMillis();
        System.out.println("Sum of prime numbers: " + sum);
        System.out.println("Time elapsed: " + (end - start) + " ms");
    }

   
    public static boolean isPrime(int n) {
      
        if (n <= 1) return false;
      
        if (n <= 3) return true;
        if (n % 2 == 0 || n % 3 == 0) return false;

       
        for (int i = 5; i * i <= n; i += 6) {
            if (n % i == 0 || n % (i + 2) == 0) return false;
        }
        return true;
    }
}
-------------------------
  singleton
  package com.patternorchestrator;
  
  package com.patternorchestrator;

@FunctionalInterface
public interface Operation {
    void execute();
}

Java

package com.patternorchestrator;

import java.util.Objects;

// ⭐ ترفند سنیور: استفاده از Record جاوا برای دستیابی به Immutability کامل و کدهای بدون Boilerplate
public record PrintOperation(String value) implements Operation {
    
    // اعتبارسنجی مقادیر نامعتبر در سازنده فشردهِ Record
    public PrintOperation {
        Objects.requireNonNull(value, "Operation value cannot be null");
        if (value.isBlank()) throw new IllegalArgumentException("Value cannot be blank");
    }

    @Override
    public void execute() {
        System.out.println(value);
    }
}

public class SingletonOrchestrator {
    private final OperationManager manager;

    private SingletonOrchestrator() {
        this.manager = new OperationManager();
    }

    public static  class InstanceHolder {
        private static final SingletonOrchestrator INSTANCE = new SingletonOrchestrator();
    }

    public static SingletonOrchestrator getInstance() {
        return InstanceHolder.INSTANCE;
    }

    public OperationManager getManager() {
        return manager;
    }
}
package com.patternorchestrator;

import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.concurrent.CopyOnWriteArrayList;

public class OperationManager {
    private  final List<Operation> operations = new CopyOnWriteArrayList<>();

    public OperationManager addOperation(Operation operation) {
        this.operations.add(operation);
    return  this;}

    public void executeAll() {
operations.forEach(Operation::execute);

    }
}package com.patternorchestrator;

import java.util.Objects;

public class OperationFactory {
    public Operation createOperation(String type, String value) {
        Objects.requireNonNull(value);
        Objects.requireNonNull(type);

        return switch (type.toLowerCase()) {
            case "print" -> new PrintOperation(value);
            default -> throw new IllegalStateException("Unexpected value: " + type.toLowerCase());
        };
    }
}package com.patternorchestrator;

import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.concurrent.CopyOnWriteArrayList;

public class OperationManager {
    private  final List<Operation> operations = new CopyOnWriteArrayList<>();

    public OperationManager addOperation(Operation operation) {
        this.operations.add(operation);
    return  this;}

    public void executeAll() {
operations.forEach(Operation::execute);

    }
}package com.patternorchestrator;

public class Main {
    public static void main(String[] args) {
        OperationFactory factory = new OperationFactory();
        SingletonOrchestrator orchestrator = SingletonOrchestrator.getInstance();
        OperationManager manager = orchestrator.getManager();

        Operation op1 = factory.createOperation("print", "Hello");
        Operation op2 = factory.createOperation("print", "Design Patterns");

        manager.addOperation(op1).addOperation(op2);

        manager.executeAll();
    }
}

-------------
upgradabilityappmodule
public class UpgradeabilityApp {
    public static void main(String[] args) {
        UpgradeManager manager = new UpgradeManager();
        
        // مدیریت ایمن منابع (بسته شدن خودکار اسکنر در صورت خروج)
        try (Scanner scanner = new Scanner(System.in)) {
            while (true) {
                System.out.println("\n1. Register module\n2. List modules\n3. Upgrade module\n4. Exit");
                String choice = scanner.nextLine().trim();
                
                try {
                    switch (choice) {
                        case "1" -> {
                            System.out.print("Module name: ");
                            String name = scanner.nextLine().trim();
                            System.out.print("Version (e.g. 1.0.0): ");
                            String version = scanner.nextLine().trim();
                            System.out.print("Is server? (y/n): ");
                            boolean isServer = scanner.nextLine().trim().equalsIgnoreCase("y");
                            
                            manager.registerModule(name, version, isServer);
                            System.out.println("Module registered successfully.");
                        }
                        case "2" -> {
                            if (manager.getModules().isEmpty()) {
                                System.out.println("No modules registered yet.");
                            } else {
                                manager.getModules().forEach(System.out::println);
                            }
                        }
                        case "3" -> {
                            System.out.print("Module name: ");
                            String name = scanner.nextLine().trim();
                            System.out.print("New version: ");
                            String version = scanner.nextLine().trim();
                            System.out.print("Is server? (y/n): ");
                            // ⭐ رفع باگ شما: اینجا متغیر isServer باید از کاربر گرفته و پاس داده شود
                            boolean isServer = scanner.nextLine().trim().equalsIgnoreCase("y");
                            
                            if (manager.upgradeModule(name, version, isServer)) {
                                System.out.println("Upgraded successfully.");
                            } else {
                                System.out.println("Upgrade failed. Module not found or new version is not higher.");
                            }
                        }
                        case "4" -> {
                            System.out.println("Exiting...");
                            return;
                        }
                        default -> System.out.println("Invalid option. Please enter 1-4.");
                    }
                } catch (IllegalArgumentException e) {
                    // در صورت ورود فرمت اشتباه نسخه، برنامه کرش نمی‌کند بلکه پیام خطا می‌دهد
                    System.err.println("Error: " + e.getMessage());
                }
            }
        }
    }
}public class ModuleVersion {
    private final String moduleName;
    private String version;
    private final boolean isServer;

    public ModuleVersion(String moduleName, String version, boolean isServer) {
        this.moduleName = moduleName;
        this.version = version;
        this.isServer = isServer;
    }

    public String getModuleName() { return moduleName; }
    public String getVersion() { return version; }
    public boolean isServer() { return isServer; }
    public void setVersion(String version) { this.version = version; }

    @Override
    public String toString() {
        return moduleName + " (" + (isServer ? "Server" : "Client") + ") - Version: " + version;
    }
}
-------------------

maintabilityrefactor
public class ItemManager {
    private final List<String> items = new ArrayList<>();

    public void addItem(String item) {
        if (item == null || item.trim().isEmpty()) {
            throw new IllegalArgumentException("Item cannot be empty.");
        }
        items.add(item.trim());
    }

    public boolean removeItem(String item) {
        if (item == null) return false;
        return items.remove(item.trim());
    }

    public List<String> getItems() {
        // بازگرداندن یک لیست غیرقابل تغییر برای حفظ Immutability
        return Collections.unmodifiableList(items);
    }
}@FunctionalInterface
public interface Command {
    void execute(ItemManager manager, Scanner scanner);
}
public enum MenuOption {
    ADD(1, "Add item", (manager, scanner) -> {
        System.out.print("Enter item: ");
        try {
            manager.addItem(scanner.nextLine());
            System.out.println("Item added successfully.");
        } catch (IllegalArgumentException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }),
    
    REMOVE(2, "Remove item", (manager, scanner) -> {
        System.out.print("Enter item to remove: ");
        if (manager.removeItem(scanner.nextLine())) {
            System.out.println("Item removed successfully.");
        } else {
            System.out.println("Item not found.");
        }
    }),
    
    LIST(3, "List items", (manager, scanner) -> {
        var items = manager.getItems();
        if (items.isEmpty()) {
            System.out.println("No items available.");
        } else {
            System.out.println("Items:");
            items.forEach(item -> System.out.println("- " + item));
        }
    }),
    
    EXIT(4, "Exit", (manager, scanner) -> {
        System.out.println("Goodbye!");
        System.exit(0);
    });

    private final int code;
    private final String description;
    private final Command command;

    MenuOption(int code, String description, Command command) {
        this.code = code;
        this.description = description;
        this.command = command;
    }

    public int getCode() { return code; }
    public String getDescription() { return description; }
    public Command getCommand() { return command; }

    // متد کمکی برای یافتن دستور از روی کد ورودی
    public static MenuOption fromCode(int code) {
        for (MenuOption option : values()) {
            if (option.getCode() == code) return option;
        }
        return null;
    }
}public class ConsoleApp {
    private final ItemManager itemManager;

    public ConsoleApp(ItemManager itemManager) {
        this.itemManager = itemManager;
    }

    public void start() {
        try (Scanner scanner = new Scanner(System.in)) {
            while (true) {
                displayMenu();
                System.out.print("Choose an option: ");
                
                try {
                    int optionCode = Integer.parseInt(scanner.nextLine().trim());
                    MenuOption selectedOption = MenuOption.fromCode(optionCode);
                    
                    if (selectedOption != null) {
                        selectedOption.getCommand().execute(itemManager, scanner);
                    } else {
                        System.out.println("Invalid option. Please select a valid number.");
                    }
                } catch (NumberFormatException e) {
                    System.out.println("Error: Please enter a numeric value.");
                }
                System.out.println(); // خط خالی برای خوانایی بهتر
            }
        }
    }

    private void displayMenu() {
        System.out.println("=== Item Manager Menu ===");
        for (MenuOption option : MenuOption.values()) {
            System.out.printf("%d. %s%n", option.getCode(), option.getDescription());
        }
    }
}


Java

package com.example;

import com.example.cli.ConsoleApp;
import com.example.core.ItemManager;

public class Main {
    public static void main(String[] args) {
        // تزریق وابستگی (Dependency Injection)
        ItemManager manager = new ItemManager();
        ConsoleApp app = new ConsoleApp(manager);
        
        // شروع برنامه
        app.start();
    }
}

    ------------------------
    
    reliability
    
    
    package com.example.reliabilitychecker;

public class NonCriticalException extends ServiceException {
    public NonCriticalException(String message) {
        super(message);
    }
}


Service.java:
Java

package com.example.reliabilitychecker;

public interface Service {
    String getName();
    boolean isCritical();
    

    boolean checkHealth() throws ServiceException; 
}

CriticalService.java:
Java

package com.example.reliabilitychecker;

public class CriticalService implements Service {
    private final String name;

    public CriticalService(String name) {
        this.name = name;
    }

    @Override
    public String getName() { return name; }

    @Override
    public boolean isCritical() { return true; }

    @Override
    public boolean checkHealth() throws CriticalException {
        if (Math.random() < 0.5) {
            throw new CriticalException("Critical Service Failure: " + name);
        }
        return true;
    }
}

NonCriticalService.java:
Java

package com.example.reliabilitychecker;

public class NonCriticalService implements Service {
    private final String name;

    public NonCriticalService(String name) {
        this.name = name;
    }

    @Override
    public String getName() { return name; }

    @Override
    public boolean isCritical() { return false; }

    @Override
    public boolean checkHealth() throws NonCriticalException {
        if (Math.random() < 0.5) {
            throw new NonCriticalException("Non-Critical Service Failure: " + name);
        }
        return true;
    }
}


SystemHealthChecker.java:
Java

package com.example.reliabilitychecker;

import java.util.List;

public class SystemHealthChecker {
    private final List<Service> services;

    public SystemHealthChecker(List<Service> services) {
        this.services = services;
    }

    public void checkAll() {
        System.out.println("--- Starting System Health Check ---");
        
        for (Service service : services) {
            try {
                service.checkHealth();
                System.out.println("✅ " + service.getName() + " is HEALTHY.");
            } catch (CriticalException e) {
                // خطای بحرانی: بلافاصله برنامه را متوقف می‌کنیم
                System.err.println("❌ FATAL: " + e.getMessage());
                System.err.println("System shutting down due to critical failure.");
                System.exit(1); // خروج با کد خطا
            } catch (NonCriticalException e) {
                // خطای غیر بحرانی: فقط لاگ می‌کنیم و ادامه می‌دهیم
                System.out.println("⚠️ WARNING: " + e.getMessage() + ". System will continue running.");
            } catch (ServiceException e) {
                // مدیریت هرگونه خطای پیش‌بینی نشده در سطح سرویس
                System.err.println("❌ Unknown Service Error: " + e.getMessage());
            }
        }
--------------

secureuseconsole


package com.example.SecureUserConsoleApp;

import javax.crypto.SecretKeyFactory;
import javax.crypto.spec.PBEKeySpec;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.security.SecureRandom;
import java.security.spec.InvalidKeySpecException;
import java.security.spec.KeySpec;
import java.sql.*;
import java.util.Base64;
import java.util.Scanner;
import java.util.logging.Level;
import java.util.logging.Logger;

public class Main {
    private static final Logger logger = Logger.getLogger(Main.class.getName());
    
    // ⭐ ترفند سنیور: ثابت نگه داشتن دیتابیس H2 در حافظه با DB_CLOSE_DELAY
    private static final String DB_URL = "jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1";
    
    // تنظیمات استاندارد PBKDF2 برای سال 2026
    private static final int ITERATIONS = 100_000;
    private static final int KEY_LENGTH = 256;
    private static final String ALGORITHM = "PBKDF2WithHmacSHA256";

    public static void main(String[] args) {
        initDatabase();

        // مدیریت ایمن منابع (try-with-resources)
        try (Scanner scanner = new Scanner(System.in)) {
            while (true) {
                System.out.println("\n--- Secure Authentication System ---");
                System.out.println("1. Register\n2. Login\n3. Exit");
                System.out.print("Choose an option: ");
                
                String choice = scanner.nextLine().trim();

                switch (choice) {
                    case "1" -> registerUser(scanner);
                    case "2" -> loginUser(scanner);
                    case "3" -> {
                        System.out.println("Exiting System...");
                        return;
                    }
                    default -> System.out.println("Invalid option. Try again.");
                }
            }
        }
    }

    private static void initDatabase() {
        // ⭐ ترفند سنیور: استفاده از Text Blocks (جاوا 15+) برای خوانایی کوئری‌ها
        String sql = """
            CREATE TABLE IF NOT EXISTS users (
                id INT AUTO_INCREMENT PRIMARY KEY,
                username VARCHAR(255) UNIQUE NOT NULL,
                password_hash VARCHAR(255) NOT NULL,
                salt VARCHAR(255) NOT NULL
            )
        """;
        try (Connection conn = DriverManager.getConnection(DB_URL, "sa", "");
             Statement stmt = conn.createStatement()) {
            stmt.execute(sql);
        } catch (SQLException e) {
            logger.log(Level.SEVERE, "Database initialization failed.", e);
            System.exit(1);
        }
    }

    private static void registerUser(Scanner scanner) {
        System.out.print("Username: ");
        String username = scanner.nextLine().trim();
        System.out.print("Password: ");
        String password = scanner.nextLine();

        if (username.isEmpty() || password.isEmpty()) {
            System.out.println("Username and password cannot be empty.");
            return;
        }

        try (Connection conn = DriverManager.getConnection(DB_URL, "sa", "")) {
            // تولید نمک تصادفی واقعی (SecureRandom)
            byte[] saltBytes = generateSalt();
            String saltBase64 = Base64.getEncoder().encodeToString(saltBytes);
            String hashBase64 = hashPassword(password, saltBytes);

            String sql = "INSERT INTO users (username, password_hash, salt) VALUES (?, ?, ?)";
            try (PreparedStatement ps = conn.prepareStatement(sql)) {
                ps.setString(1, username);
                ps.setString(2, hashBase64);
                ps.setString(3, saltBase64);
                ps.executeUpdate();
                System.out.println("✅ Registration successful!");
            }
        } catch (SQLException e) {
            // جلوگیری از ثبت‌نام کاربر تکراری (مدیریت خطای UNIQUE)
            if (e.getErrorCode() == 23505) { 
                System.out.println("❌ Registration failed: Username already exists.");
            } else {
                logger.log(Level.WARNING, "Database error during registration", e);
            }
        } catch (Exception e) {
            logger.log(Level.SEVERE, "Cryptography error", e);
        }
    }

    private static void loginUser(Scanner scanner) {
        System.out.print("Username: ");
        String username = scanner.nextLine().trim();
        System.out.print("Password: ");
        String password = scanner.nextLine();

        String sql = "SELECT password_hash, salt FROM users WHERE username = ?";

        try (Connection conn = DriverManager.getConnection(DB_URL, "sa", "");
             PreparedStatement ps = conn.prepareStatement(sql)) {

            ps.setString(1, username);
            try (ResultSet rs = ps.executeQuery()) {
                if (rs.next()) {
                    String storedHash = rs.getString("password_hash");
                    String storedSaltBase64 = rs.getString("salt");

                    // تبدیل نمک ذخیره شده به بایت و هش کردن رمز عبور ورودی با همان نمک
                    byte[] saltBytes = Base64.getDecoder().decode(storedSaltBase64);
                    String computedHash = hashPassword(password, saltBytes);

                    // ⭐ ترفند امنیتی سنیور: استفاده از MessageDigest.isEqual برای جلوگیری از Timing Attack
                    if (MessageDigest.isEqual(storedHash.getBytes(), computedHash.getBytes())) {
                        System.out.println("✅ Login successful! Welcome, " + username + ".");
                    } else {
                        System.out.println("❌ Login failed: Incorrect password.");
                    }
                } else {
                    System.out.println("❌ Login failed: Username not found.");
                }
            }
        } catch (Exception e) {
            logger.log(Level.SEVERE, "Login process error", e);
        }
    }

    // تولید نمک با امنیت رمزنگاری (Cryptographically Secure)
    private static byte[] generateSalt() {
        SecureRandom random = new SecureRandom();
        byte[] salt = new byte[16];
        random.nextBytes(salt);
        return salt;
    }

    private static String hashPassword(String password, byte[] salt) throws NoSuchAlgorithmException, InvalidKeySpecException {
        KeySpec spec = new PBEKeySpec(password.toCharArray(), salt, ITERATIONS, KEY_LENGTH);
        SecretKeyFactory factory = SecretKeyFactory.getInstance(ALGORITHM);
        byte[] hash = factory.generateSecret(spec).getEncoded();
        return Base64.getEncoder().encodeToString(hash);
    }
}
--------------------------------------------------------------
configurablesettingapp
package com.example.config;

import java.io.FileInputStream;
import java.io.IOException;
import java.io.InputStream;
import java.util.Properties;

public class SettingsLoader {
    private final String configFilePath;
    
    // ⭐ ترفند سنیور: استفاده از volatile برای تضمین آپدیت شدن آنی رفرنس در تمام Threadها
    private volatile Properties properties;

    public SettingsLoader(String configFilePath) {
        this.configFilePath = configFilePath;
        this.properties = new Properties(); // جلوگیری از NullPointerException قبل از اولین لود
        load();
    }

    public void load() {
        // ایجاد یک نمونه کاملاً جدید برای لود کردن (جلوگیری از تغییر دیتای در حال استفاده)
        Properties newProperties = new Properties();
        
        try (InputStream input = new FileInputStream(configFilePath)) {
            newProperties.load(input);
            
            // ⭐ تعویض اتمیک (Atomic Swap): هیچ Thread ای دیتای نصفه‌کاره نمی‌بیند
            this.properties = newProperties;
            
        } catch (IOException e) {
            // برنامه‌نویسی تدافعی: اگر فایل خراب بود، برنامه کرش نمی‌کند و تنظیمات قبلی حفظ می‌شود
            System.err.println("Error reloading config: " + e.getMessage() + ". Retaining previous settings.");
        }
    }

    public String get(String key) {
        // خواندن بسیار سریع و بدون نیاز به Lock
        return properties.getProperty(key);
    }
}

۲. کلاس Main.java (رابط کاربری تمیز و مدرن)
Java

package com.example;

import com.example.config.SettingsLoader;
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        String configFile = "application.properties";
        SettingsLoader loader = new SettingsLoader(configFile);

        // مدیریت ایمن منابع (try-with-resources)
        try (Scanner scanner = new Scanner(System.in)) {
            System.out.println("System initialized. Enter setting key, 'reload', or 'exit':");

            while (true) {
                System.out.print("> ");
                String input = scanner.nextLine().trim();

                if (input.isEmpty()) continue;

                // ⭐ استفاده از Switch Expression در جاوا مدرن
                switch (input.toLowerCase()) {
                    case "exit" -> {
                        System.out.println("Exiting application...");
                        return;
                    }
                    case "reload" -> {
                        loader.load();
                        System.out.println("✅ Configuration reloaded successfully.");
                    }
                    default -> {
                        String value = loader.get(input);
                        if (value == null) {
                            System.out.println("⚠️ Key '" + input + "' not found in configuration.");
                        } else {
                            System.out.println("🔹 " + input + " = " + value);
                        }
                    }
                }
            }
        }
    }
}


---------------------
componentlevergability

public interface Component {
    void execute();
}
۲. پیاده‌سازی جزء شترک


src/main/java/org/example/SharedComponent.java
Java

package org.example;

public class SharedComponent implements Component {
    @Override
    public void execute() {
        System.out.println("Shared component logic executed.");
    }
}



src/main/java/org/example/Product.java
Java

package org.example;

public interface Product {
    void run();
}


src/main/java/org/example/ProductA.java
Java

package org.example;

import java.util.Objects;

public class ProductA implements Product {
    private final Component sharedComponent;

    // تزریق وابستگی (Dependency Injection)
    public ProductA(Component sharedComponent) {
        // برنامه‌نویسی تدافعی برای جلوگیری از خطاهای احتمالی
        this.sharedComponent = Objects.requireNonNull(sharedComponent, "Component cannot be null");
    }

    @Override
    public void run() {
        sharedComponent.execute();
        System.out.println("ProductA logic done");
    }
}

src/main/java/org/example/ProductB.java
Java

package org.example;

import java.util.Objects;

public class ProductB implements Product {
    private final Component sharedComponent;

    public ProductB(Component sharedComponent) {
        this.sharedComponent = Objects.requireNonNull(sharedComponent, "Component cannot be null");
    }

    @Override
    public void run() {
        sharedComponent.execute();
        System.out.println("ProductB logic done");
    }
}


src/main/java/org/example/Main.java
Java

package org.example;

import java.util.List;

public class Main {
    public static void main(String[] args) {
      
        Component sharedComponent = new SharedComponent();

 
        Product productA = new ProductA(sharedComponent);
        Product productB = new ProductB(sharedComponent);

  
        List<Product> products = List.of(productA, productB);
        products.forEach(Product::run);
    }
}

---------------------------------------------------------------------------------------------------------------------------------------------
        localizationconsoleapp
        
        package com.example.localization;

import java.text.MessageFormat;
import java.util.Locale;
import java.util.ResourceBundle;

public class MessageProvider {
    private ResourceBundle bundle;

    public MessageProvider(String languageTag) {
        setLanguage(languageTag);
    }

    public void setLanguage(String languageTag) {
        // ⭐ ترفند سنیور: استفاده از forLanguageTag که استاندارد مدرن جاوا (BCP 47) است
        Locale locale = Locale.forLanguageTag(languageTag);
        this.bundle = ResourceBundle.getBundle("messages", locale);
    }

    public String get(String key) {
        return bundle.getString(key);
    }

    // ⭐ ترفند سنیور: استفاده از MessageFormat برای تزریق متغیرها به داخل رشته‌های ترجمه‌شده
    public String format(String key, Object... args) {
        return MessageFormat.format(bundle.getString(key), args);
    }
}
import java.util.Scanner;

public class LocalizationApp {
    public static void main(String[] args) {
        // استفاده از try-with-resources برای جلوگیری از نشت حافظه
        try (Scanner scanner = new Scanner(System.in)) {
            
            System.out.println("Select language / زبان را انتخاب کنید (en/fa): ");
            String initialLang = scanner.nextLine().trim().toLowerCase();
            initialLang = initialLang.equals("fa") ? "fa" : "en"; // Default to English
            
            // نمونه‌سازی از کلاسی که وضعیت زبان را مدیریت می‌کند
            MessageProvider messages = new MessageProvider(initialLang);
            System.out.println(messages.get("welcome"));

            // دریافت نام
            System.out.println(messages.get("enter.name"));
            String name = scanner.nextLine().trim();

            // پیشنهاد تغییر زبان (با پیام ترجمه‌شده بر اساس زبان فعلی)
            promptLanguageChange(scanner, messages);

            // دریافت سن
            System.out.println(messages.get("enter.age"));
            String age = scanner.nextLine().trim();

            // پیشنهاد مجدد تغییر زبان
            promptLanguageChange(scanner, messages);

            // ⭐ چاپ خلاصه با استفاده از MessageFormat که در تمام زبان‌ها ساختار درستی دارد
            System.out.println(messages.format("summary", name, age));
        }
    }

    private static void promptLanguageChange(Scanner scanner, MessageProvider messages) {
        // پیام تغییر زبان اکنون از ResourceBundle خوانده می‌شود، نه هاردکد!
        System.out.println(messages.get("change.language"));
        String input = scanner.nextLine().trim().toLowerCase();
        
        if (input.equals("en") || input.equals("fa")) {
            messages.setLanguage(input);
        }
    }
}-------------------extensibleprocessor
@FunctionalInterface
public interface StringProcessor {
    String process(String input);
}


Java

package com.example.processor;

public class UpperCaseProcessor implements StringProcessor {
    @Override
    public String process(String input) {
     
        return input == null ? null : input.toUpperCase();
    }
}


Java

package com.example.processor;

public class ExclamationProcessor implements StringProcessor {
    @Override
    public String process(String input) {
        return input == null ? null : input + "!";
    }
}


Java

package com.example.processor;

import java.util.List;
import java.util.Objects;
import java.util.stream.Collectors;

public class ProcessorManager {
    

    private final List<StringProcessor> processors;

    // تزریق وابستگی از طریق سازنده (Constructor Injection)
    public ProcessorManager(List<StringProcessor> processors) {
        // ایجاد یک کپی غیرقابل تغییر (Immutable) از لیست برای جلوگیری از دستکاری لیست از بیرون
        this.processors = List.copyOf(Objects.requireNonNull(processors, "Processors list cannot be null"));
    }

    public List<String> processAll(List<String> items) {
        if (items == null || items.isEmpty()) {
            return List.of();
        }

        return items.stream()
                .map(this::applyProcessors)
                .collect(Collectors.toList());
    }


    private String applyProcessors(String item) {
        String result = item;
        for (StringProcessor processor : processors) {
            result = processor.process(result);
        }
        return result;
    }
}


Java

package com.example.processor;

import java.util.List;

public class Main {
    public static void main(String[] args) {
        
  
        List<StringProcessor> pipeline = List.of(
                new UpperCaseProcessor(),
                new ExclamationProcessor()
                // new QuestionMarkProcessor() <- توسعه‌پذیری بی‌نهایت بدون تغییر سایر فایل‌ها
        );

        // ۲. تزریق خط لوله به منیجر
        ProcessorManager manager = new ProcessorManager(pipeline);

  
        List<String> data = List.of("Hello", "World", "Java");
        List<String> result = manager.processAll(data);

        result.forEach(System.out::println);
    }
}
-------------------------------------- javaauthconsuleapp
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.security.SecureRandom;
import java.util.Base64;
import java.util.HashMap;
import java.util.Map;
import java.util.Scanner;

public class Main {
    
    record User(String username, String passwordHash, String salt) {}

  
    private static final Map<String, User> usersDatabase = new HashMap<>();

    public static void main(String[] args) {

        try (Scanner scanner = new Scanner(System.in)) {
            while (true) {
                System.out.println("\n--- Secure Auth System ---");
                System.out.println("1. Register\n2. Login\n3. Exit");
                System.out.print("Choose an option: ");
                
                String choice = scanner.nextLine().trim();

                switch (choice) {
                    case "1" -> registerUser(scanner);
                    case "2" -> loginUser(scanner);
                    case "3" -> {
                        System.out.println("Exiting System...");
                        return;
                    }
                    default -> System.out.println("Invalid option. Please try again.");
                }
            }
        }
    }

    private static void registerUser(Scanner scanner) {
        System.out.print("Enter username: ");
        String username = scanner.nextLine().trim();
        
        if (usersDatabase.containsKey(username)) {
            System.out.println("❌ Username already exists.");
            return;
        }

        System.out.print("Enter password: ");
        String password = scanner.nextLine();

        if (password.isBlank()) {
            System.out.println("❌ Password cannot be empty.");
            return;
        }

        // تولید نمک (Salt) کاملاً تصادفی برای این کاربر
        String salt = generateSalt();
        // هش کردن رمز عبور به همراه نمک
        String hashedPassword = hashPassword(password, salt);

        // ذخیره کاربر در سیستم
        usersDatabase.put(username, new User(username, hashedPassword, salt));
        System.out.println("✅ User registered successfully.");
    }

    private static void loginUser(Scanner scanner) {
        System.out.print("Enter username: ");
        String username = scanner.nextLine().trim();
        System.out.print("Enter password: ");
        String password = scanner.nextLine();

        User user = usersDatabase.get(username);

        if (user != null) {
            // هش کردن رمز عبور وارد شده با نمکِ ذخیره شده در دیتابیس برای این کاربر
            String computedHash = hashPassword(password, user.salt());

            // ⭐ ترفند امنیتی سنیور: استفاده از MessageDigest.isEqual برای جلوگیری از Timing Attack
            if (MessageDigest.isEqual(user.passwordHash().getBytes(), computedHash.getBytes())) {
                System.out.println("✅ Login successful. Welcome, " + username + "!");
                return;
            }
        }
        
        // پیام خطای یکسان برای جلوگیری از لو رفتن وجود یا عدم وجود نام کاربری (Security Best Practice)
        System.out.println("❌ Invalid username or password.");
    }


    private static String generateSalt() {
        SecureRandom random = new SecureRandom();
        byte[] saltBytes = new byte[16];
        random.nextBytes(saltBytes);
        return Base64.getEncoder().encodeToString(saltBytes); // استفاده از Base64 به جای حلقه for و Hex
    }


    private static String hashPassword(String password, String saltBase64) {
        try {
            MessageDigest digest = MessageDigest.getInstance("SHA-256");
        
            digest.update(Base64.getDecoder().decode(saltBase64));
       
            byte[] hashBytes = digest.digest(password.getBytes(StandardCharsets.UTF_8));
            
            // بازگرداندن خروجی به صورت Base64 (بسیار تمیزتر و سریع‌تر از حلقه هگزادسیمال)
            return Base64.getEncoder().encodeToString(hashBytes);
            
        } catch (NoSuchAlgorithmException e) {
            throw new RuntimeException("Fatal Error: Hashing algorithm not found", e);
        }
    }
}
---------------------------------
javasystemcontinuitychallenge
package com.example.continuity;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.nio.file.StandardOpenOption;
import java.util.List;
import java.util.concurrent.CopyOnWriteArrayList;

public class DataStore {
    // مسیر فایل ذخیره‌سازی
    private static final Path FILE_PATH = Paths.get("database.txt");
    
    // ⭐ ترفند سنیور: استفاده از لیست Thread-Safe برای محیط‌های واقعی
    private final List<String> dataList;

    public DataStore() {
        this.dataList = new CopyOnWriteArrayList<>();
        recoverData(); // بازیابی خودکار داده‌ها در زمان بوت شدن سیستم
    }

    // متد خصوصی برای بازیابی داده‌ها (Continuity)
    private void recoverData() {
        try {
            if (Files.exists(FILE_PATH)) {
                // استفاده از NIO.2 برای خواندن بسیار سریع تمام خطوط
                dataList.addAll(Files.readAllLines(FILE_PATH));
            }
        } catch (IOException e) {
            System.err.println("Critical Error: Failed to recover data -> " + e.getMessage());
        }
    }

    public void addData(String data) {
        if (data == null || data.isBlank()) return; // برنامه‌نویسی تدافعی
        
        dataList.add(data);
        persistData(data); // بلافاصله در فایل ذخیره می‌شود
    }

    // متد خصوصی برای ذخیره دائم روی دیسک (Append Mode)
    private void persistData(String data) {
        try {
            // ⭐ ترفند سنیور: استفاده از Files.writeString با حالت APPEND و CREATE
            Files.writeString(FILE_PATH, data + System.lineSeparator(), 
                    StandardOpenOption.CREATE, 
                    StandardOpenOption.APPEND);
        } catch (IOException e) {
            System.err.println("Critical Error: Failed to persist data -> " + e.getMessage());
        }
    }

    public List<String> getAllData() {
        // ⭐ ترفند سنیور: بازگرداندن یک کپی غیرقابل تغییر (Immutable) برای جلوگیری از دستکاری از بیرون
        return List.copyOf(dataList);
    }
}

۲. کلاس Main.java (رابط کاربری تمیز و بدون منطق بیزینس)

حالا کلاس Main کاملاً خلوت شده است و هیچ اطلاعی از وجود فایل .txt ندارد!
Java

package com.example.continuity;

import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        // زمان نمونه‌سازی، DataStore خودش داده‌های قبلی را از فایل لود می‌کند
        DataStore dataStore = new DataStore();
        
        // مدیریت ایمن منابع با try-with-resources
        try (Scanner scanner = new Scanner(System.in)) {
            while (true) {
                System.out.println("\n=== Continuity System ===");
                System.out.println("1. Add Data");
                System.out.println("2. Show All Data");
                System.out.println("3. Exit");
                System.out.print("Choose an option: ");
                
                String input = scanner.nextLine().trim();

                // ⭐ استفاده از Switch Expression مدرن جاوا 21
                switch (input) {
                    case "1" -> {
                        System.out.print("Enter data: ");
                        String data = scanner.nextLine().trim();
                        dataStore.addData(data);
                        System.out.println("✅ Data saved securely.");
                    }
                    case "2" -> {
                        System.out.println("--- Database Records ---");
                        var allData = dataStore.getAllData();
                        if (allData.isEmpty()) {
                            System.out.println("No records found.");
                        } else {
                            allData.forEach(System.out::println);
                        }
                    }
                    case "3" -> {
                        System.out.println("Exiting System. Data is safe.");
                        return;
                    }
                    default -> System.out.println("❌ Invalid option. Try again.");
                }
            }
        }
    }
}
------------------------refactormaintainableprocessor


Operation.java:
Java

package org.example;

import java.util.List;

public interface Operation {
    String getName(); // نام عملیات برای نمایش در منو
    double execute(List<Integer> numbers); // منطق محاسبه
}


SumOperation.java:
Java

package org.example;
import java.util.List;

public class SumOperation implements Operation {
    @Override public String getName() { return "Sum"; }
    @Override public double execute(List<Integer> numbers) {
        return numbers.stream().mapToInt(Integer::intValue).sum();
    }
}

MultiplyOperation.java:
Java

package org.example;
import java.util.List;

public class MultiplyOperation implements Operation {
    @Override public String getName() { return "Multiply"; }
    @Override public double execute(List<Integer> numbers) {
        return numbers.stream().reduce(1, (a, b) -> a * b);
    }
}

MaxOperation.java:
Java

package org.example;
import java.util.List;

public class MaxOperation implements Operation {
    @Override public String getName() { return "Max"; }
    @Override public double execute(List<Integer> numbers) {
        return numbers.stream().max(Integer::compareTo).orElse(0);
    }
}

MinOperation.java:
Java

package org.example;
import java.util.List;

public class MinOperation implements Operation {
    @Override public String getName() { return "Min"; }
    @Override public double execute(List<Integer> numbers) {
        return numbers.stream().min(Integer::compareTo).orElse(0);
    }
}


Java

package org.example;
import java.util.List;

public class AverageOperation implements Operation {
    @Override public String getName() { return "Average"; }
    @Override public double execute(List<Integer> numbers) {
        return numbers.stream().mapToInt(Integer::intValue).average().orElse(0.0);
    }
}



Main.java:
Java

package org.example;

import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import java.util.Scanner;
import java.util.ServiceLoader;

public class Main {
    public static void main(String[] args) {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
        
        // ⭐ ترفند سنیور: کشف داینامیک کلاس‌ها با ServiceLoader (Java SPI)
        List<Operation> operations = new ArrayList<>();
        ServiceLoader.load(Operation.class).forEach(operations::add);

        if (operations.isEmpty()) {
            System.err.println("No operations found in the system!");
            return;
        }

        try (Scanner scanner = new Scanner(System.in)) {
            System.out.println("=== Dynamic Calculator ===");
            
            // تولید منو به صورت داینامیک از روی کلاس‌های موجود
            for (int i = 0; i < operations.size(); i++) {
                System.out.printf("%d) %s  ", (i + 1), operations.get(i).getName());
            }
            System.out.println("\nChoose operation:");

            if (scanner.hasNextInt()) {
                int opIndex = scanner.nextInt();
                
                // برنامه‌نویسی تدافعی: بررسی مرزهای ورودی کاربر
                if (opIndex > 0 && opIndex <= operations.size()) {
                    Operation selectedOp = operations.get(opIndex - 1);
                    double result = selectedOp.execute(numbers);
                    
                    // قالب‌بندی خروجی (اگر عدد صحیح است بدون اعشار چاپ شود)
                    if (result == (long) result) {
                        System.out.printf("Result of %s is: %d%n", selectedOp.getName(), (long) result);
                    } else {
                        System.out.printf("Result of %s is: %.2f%n", selectedOp.getName(), result);
                    }
                } else {
                    System.out.println("❌ Invalid operation selection.");
                }
            } else {
                System.out.println("❌ Invalid input. Please enter a number.");
            }
        }
    }
}
-------------------------------------
transactionprovacy
import javax.crypto.Cipher;
import javax.crypto.SecretKey;
import javax.crypto.SecretKeyFactory;
import javax.crypto.spec.GCMParameterSpec;
import javax.crypto.spec.PBEKeySpec;
import javax.crypto.spec.SecretKeySpec;
import java.io.IOException;
import java.nio.ByteBuffer;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.security.SecureRandom;
import java.security.spec.KeySpec;

public class TransactionManager {
    private static final Path FILE = Path.of("transaction.dat");
    
    // تنظیمات استاندارد رمزنگاری امن (Enterprise Grade)
    private static final String ENCRYPTION_ALGO = "AES/GCM/NoPadding";
    private static final int TAG_LENGTH_BIT = 128;
    private static final int IV_LENGTH_BYTE = 12; // 12 bytes is highly recommended for GCM
    private static final int SALT_LENGTH_BYTE = 16;
    private static final int ITERATION_COUNT = 65536; // جلوگیری از حملات Brute-Force
    private static final int KEY_LENGTH = 256;

    public void saveTransaction(String data) {
        if (data == null || data.isEmpty()) {
            throw new IllegalArgumentException("Transaction data cannot be empty");
        }

        try {
            // ۱. تولید Salt و IV کاملاً تصادفی برای این تراکنش
            byte[] salt = getRandomNonce(SALT_LENGTH_BYTE);
            byte[] iv = getRandomNonce(IV_LENGTH_BYTE);

            // ۲. ساخت کلید امن از روی رمز عبور
            SecretKey aesKeyFromPassword = getAESKeyFromPassword(getPassword(), salt);

            // ۳. پیکربندی Cipher برای رمزگذاری
            Cipher cipher = Cipher.getInstance(ENCRYPTION_ALGO);
            cipher.init(Cipher.ENCRYPT_MODE, aesKeyFromPassword, new GCMParameterSpec(TAG_LENGTH_BIT, iv));

            // ۴. رمزگذاری داده‌ها
            byte[] cipherText = cipher.doFinal(data.getBytes(StandardCharsets.UTF_8));

            // ۵. ترکیب (Concat) فایل خروجی: [Salt] + [IV] + [Encrypted Data]
            // این مقادیر (Salt و IV) راز نیستند و باید کنار داده ذخیره شوند تا در زمان رمزگشایی در دسترس باشند
            byte[] finalFileContent = ByteBuffer.allocate(salt.length + iv.length + cipherText.length)
                    .put(salt)
                    .put(iv)
                    .put(cipherText)
                    .array();

            Files.write(FILE, finalFileContent);
            
        } catch (Exception e) {
            throw new RuntimeException("Encryption failed! Secure data could not be saved.", e);
        }
    }

    public String loadTransaction() {
        if (!Files.exists(FILE)) {
            return "No transaction data found.";
        }

        try {
            byte[] fileContent = Files.readAllBytes(FILE);

            // ۱. بررسی طول فایل برای جلوگیری از خطای بافر
            if (fileContent.length < SALT_LENGTH_BYTE + IV_LENGTH_BYTE) {
                throw new IllegalArgumentException("Corrupted or invalid transaction file");
            }

            // ۲. استخراج Salt, IV و متن رمزنگاری شده از فایل
            ByteBuffer bb = ByteBuffer.wrap(fileContent);
            byte[] salt = new byte[SALT_LENGTH_BYTE];
            bb.get(salt);
            byte[] iv = new byte[IV_LENGTH_BYTE];
            bb.get(iv);
            byte[] cipherText = new byte[bb.remaining()];
            bb.get(cipherText);

            // ۳. بازتولید کلید از رمز عبور (باید با رمز عبور زمان ذخیره یکسان باشد)
            SecretKey aesKeyFromPassword = getAESKeyFromPassword(getPassword(), salt);

            // ۴. پیکربندی Cipher برای رمزگشایی
            Cipher cipher = Cipher.getInstance(ENCRYPTION_ALGO);
            cipher.init(Cipher.DECRYPT_MODE, aesKeyFromPassword, new GCMParameterSpec(TAG_LENGTH_BIT, iv));

            // ۵. رمزگشایی داده‌ها
            byte[] plainText = cipher.doFinal(cipherText);
            return new String(plainText, StandardCharsets.UTF_8);

        } catch (javax.crypto.AEADBadTagException e) {
            // خطای کلیدی GCM: رمز عبور اشتباه است یا فایل دستکاری شده است
            throw new SecurityException("Decryption failed! Incorrect password or corrupted data.", e);
        } catch (Exception e) {
            throw new RuntimeException("Decryption process encountered an error.", e);
        }
    }

    // متد کمکی: دریافت رمز عبور از محیط یا استفاده از مقدار پیش‌فرض
    private char[] getPassword() {
        String password = System.getenv("TX_PASSWORD");
        if (password == null || password.isEmpty()) {
            password = "DefaultSecurePassword123!"; // مقدار پیش‌فرض ایمن‌سازی شده
        }
        return password.toCharArray();
    }

    // تولید اعداد تصادفی امن (Cryptographically Secure)
    private byte[] getRandomNonce(int numBytes) {
        byte[] nonce = new byte[numBytes];
        new SecureRandom().nextBytes(nonce);
        return nonce;
    }

    // تبدیل رمز عبور انسانی به کلید 256 بیتی قدرتمند با استفاده از PBKDF2
    private SecretKey getAESKeyFromPassword(char[] password, byte[] salt) throws Exception {
        SecretKeyFactory factory = SecretKeyFactory.getInstance("PBKDF2WithHmacSHA256");
        KeySpec spec = new PBEKeySpec(password, salt, ITERATION_COUNT, KEY_LENGTH);
        SecretKey secret = new SecretKeySpec(factory.generateSecret(spec).getEncoded(), "AES");
        return secret;
    }
}
performancetunningaggreeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeegatttion
public class Main {
    public static void main(String[] args) {
        int dataSize = 200_000_000;
        
        // ⭐ ترفند سنیور ۱: استفاده از آرایه Primitive
        // مصرف رم از ۵ گیگابایت به حدود ۸۰۰ مگابایت کاهش می‌یابد و سربار Resize حذف می‌شود
        int[] data = new int[dataSize];
        Random random = new Random();
        
        for (int i = 0; i < dataSize; i++) {
            data[i] = random.nextInt(100);
        }

        long start = System.currentTimeMillis();
        
        // نتیجه باید long باشد تا سرریز نشود
        long sum = DataAggregator.aggregateSum(data); 
        
        long end = System.currentTimeMillis();
        System.out.println("Sum: " + sum);
        System.out.println("Elapsed: " + (end - start) + " ms");
    }
}

۲. فایل DataAggregator.java (پردازش موازی و ایمن)
Java

package com.example.performance;

import java.util.Arrays;

public class DataAggregator {
    
    // ⭐ ترفند سنیور ۲: دریافت آرایه primitive و بازگرداندن long
    public static long aggregateSum(int[] data) {
        
        // روش اول: استفاده از پردازش موازی (Parallel Stream)
        // این روش روی پردازنده‌های چند هسته‌ای برای ۲۰۰ میلیون رکورد فوق‌العاده سریع است
        return Arrays.stream(data)
                .parallel()
                .asLongStream() // تبدیل امن به Long برای جلوگیری از Overflow
                .sum();

        /* * روش دوم: حلقه for سنتی (CPU Cache Friendly)
         * اگر سیستم تک‌هسته‌ای باشد، این روش از استریم هم سریع‌تر است:
         * * long sum = 0;
         * for (int i = 0; i < data.length; i++) {
         * sum += data[i];
         * }
         * return sum;
         */
    }
}

-----
localizationconsuleaoo
prompt.language=Select language / انتخاب زبان (en/fa):
prompt.name=Enter your name:
greeting.hello=Hello {0}, welcome to our application!
error.invalid=Invalid input.

فایل messages_fa.properties (فایل فارسی):
Properties

prompt.name=لطفاً نام خود را وارد کنید:
greeting.hello=سلام {0}، به برنامه ما خوش آمدید!
error.invalid=ورودی نامعتبر است.

۲. کلاس I18nManager.java (مدیریت متمرکز زبان - Abstraction)

این کلاس وظیفه کپسوله‌سازی منطق ترجمه را بر عهده دارد تا کد اصلی شلوغ نشود.
Java

package com.example.localization;

import java.text.MessageFormat;
import java.util.Locale;
import java.util.ResourceBundle;

public class I18nManager {
    private ResourceBundle bundle;

    // بارگذاری پیش‌فرض با زبان انگلیسی
    public I18nManager() {
        setLocale(Locale.ENGLISH);
    }

    public void setLocale(Locale locale) {
        this.bundle = ResourceBundle.getBundle("messages", locale);
    }

    // متد منعطف برای گرفتن پیام (با یا بدون پارامتر)
    public String getMessage(String key, Object... args) {
        if (bundle == null || !bundle.containsKey(key)) {
            return "!" + key + "!"; // مدیریت خطای نبودن کلید در فایل
        }
        String message = bundle.getString(key);
        return MessageFormat.format(message, args);
    }
}

۳. کلاس LocalizationApp.java (نقطه ورود تمیز و بدون هاردکد)
Java

package com.example.localization;

import java.util.Locale;
import java.util.Scanner;

public class LocalizationApp {
    public static void main(String[] args) {
        // مدیریت ایمن منابع با try-with-resources
        try (Scanner scanner = new Scanner(System.in)) {
            
            // نمونه‌سازی مدیر زبان (پیش‌فرض انگلیسی برای پرسیدن سوال اول)
            I18nManager i18n = new I18nManager();

            // هیچ متنی هاردکد نشده است! پیام انتخاب زبان از فایل خوانده می‌شود
            System.out.println(i18n.getMessage("prompt.language"));
            String lang = scanner.nextLine().trim().toLowerCase();

            // ⭐ ترفند سنیور: استفاده از Locale.of به جای سازنده منسوخ‌شده
            // همچنین استفاده از برنامه‌نویسی تدافعی برای مقادیر نامعتبر
            Locale selectedLocale = lang.equals("fa") ? Locale.of("fa") : Locale.of("en");
            
            // تغییر زبان برنامه بر اساس انتخاب کاربر
            i18n.setLocale(selectedLocale);

            // دریافت نام با پیام ترجمه‌شده
            System.out.println(i18n.getMessage("prompt.name"));
            String name = scanner.nextLine().trim();

            if (name.isEmpty()) {
                System.out.println(i18n.getMessage("error.invalid"));
                return;
            }

            // چاپ پیام نهایی داینامیک
            System.out.println(i18n.getMessage("greeting.hello", name));
        }
    }
}
-----------------------
-----------------------
intallabilityevaluator
public class InstallabilityEvaluator {

    public static void main(String[] args) {
        List<ChallengeReport> reports = new ArrayList<>();

        // ۱. مدیریت ایمن منابع (try-with-resources) برای جلوگیری از Memory Leak
        try (Scanner scanner = new Scanner(System.in)) {
            
            // برنامه‌نویسی تدافعی: بررسی صحت ورودی عدد
            if (!scanner.hasNextLine()) return;
            int n;
            try {
                n = Integer.parseInt(scanner.nextLine().trim());
            } catch (NumberFormatException e) {
                System.err.println("Error: Invalid number format for platform count.");
                return;
            }

            for (int i = 0; i < n; i++) {
                if (!scanner.hasNextLine()) break;
                
                String platform = scanner.nextLine().trim();
                String timeRequired = scanner.nextLine().trim();
                String manualEffort = scanner.nextLine().trim();
                String automationLevel = scanner.nextLine().trim();

                reports.add(new ChallengeReport(platform, timeRequired, manualEffort, automationLevel));
            }

            // ⭐ ترفند سنیور: استفاده از Collectors.joining
            // این متد به صورت کاملاً خودکار و بهینه، مشکل کامای آخر و براکت‌های ابتدا و انتها را حل می‌کند
            String jsonOutput = reports.stream()
                    .map(ChallengeReport::toJson)
                    .collect(Collectors.joining(",\n", "[\n", "\n]"));

            System.out.println(jsonOutput);

        } catch (Exception e) {
            System.err.println("An unexpected error occurred: " + e.getMessage());
        }
    }

    // ⭐ ترفند سنیور: استفاده از Record جاوا برای دیتای تغییرناپذیر (Immutable)
    record ChallengeReport(String platform, String timeRequired, String manualEffort, String automationLevel) {
        
        public String toJson() {
            // استفاده از Text Blocks (جاوا 15+) و متد formatted برای خوانایی بی‌نظیر
            return """
                    {"platform":"%s","timeRequired":"%s","manualEffort":"%s","automationLevel":"%s"}"""
                    .formatted(
                            escapeJson(platform),
                            escapeJson(timeRequired),
                            escapeJson(manualEffort),
                            escapeJson(automationLevel)
                    );
        }

        // برنامه‌نویسی تدافعی: جلوگیری از خراب شدن ساختار JSON در صورت ورود کاراکتر (") توسط کاربر
        private String escapeJson(String input) {
            if (input == null) return "";
            return input.replace("\"", "\\\"");
        }
    }
}
--------------------------
flexibleprocessorframework

        package com.example.processor;

public interface Processor {
    // نامی که کلاینت برای صدا زدن این پردازشگر استفاده می‌کند
    String getName(); 
    
    // منطق پردازش
    String process(String input);
}

۲. پیاده‌سازی پردازشگرها (مستقل و کپسوله)

فایل UppercaseProcessor.java:
Java

package com.example.processor;

public class UppercaseProcessor implements Processor {
    @Override
    public String getName() {
        return "uppercase";
    }

    @Override
    public String process(String input) {
        return input == null ? null : input.toUpperCase(); // برنامه‌نویسی تدافعی
    }
}

فایل ReverseProcessor.java:
Java

package com.example.processor;

public class ReverseProcessor implements Processor {
    @Override
    public String getName() {
        return "reverse";
    }

    @Override
    public String process(String input) {
        return input == null ? null : new StringBuilder(input).reverse().toString();
    }
}



package com.example.processor;

import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class ProcessorManager {
    
    // ⭐ ترفند سنیور: استفاده از ConcurrentHashMap برای اطمینان از Thread-Safety در سیستم‌های همزمان
    private final Map<String, Processor> registry = new ConcurrentHashMap<>();

    // متد ثبت‌نام (Register) برای اضافه کردن داینامیک پردازشگرها
    public void register(Processor processor) {
        if (processor != null) {
            registry.put(processor.getName().toLowerCase(), processor);
        }
    }

    // متد پردازش با استفاده از نامِ پردازشگر (بدون وابستگی به کلاس واقعی)
    public String process(String processorName, String input) {
        Processor processor = registry.get(processorName.toLowerCase());
        
        if (processor == null) {
            throw new IllegalArgumentException("Processor not found: " + processorName);
        }
        
        return processor.process(input);
    }
}


Java

package com.example.processor;

public class Main {
    public static void main(String[] args) {
        ProcessorManager manager = new ProcessorManager();
        
        // ۱. مرحله پیکربندی سیستم (Bootstrapping): پردازشگرها رجیستر می‌شوند
        manager.register(new UppercaseProcessor());
        manager.register(new ReverseProcessor());
        // manager.register(new ReplaceSpaceProcessor()); <-- افزودن افزونه جدید به همین سادگی است

        String input = "hello world";

        // ۲. مرحله استفاده (Execution): کلاینت فقط نام استراتژی را صدا می‌زند، نه کلاس آن را!
        try {
            System.out.println("Uppercase: " + manager.process("uppercase", input));
            System.out.println("Reverse: " + manager.process("reverse", input));
            
            // تست برنامه‌نویسی تدافعی
            System.out.println(manager.process("unknown", input)); 
        } catch (IllegalArgumentException e) {
            System.err.println("Error: " + e.getMessage());
        }
    }
}
--------------------------------crossplatformdbcconnector
package org.example;

import java.sql.SQLException;

public interface DatabaseConnector extends AutoCloseable {
    void connect(String url, String username, String password) throws SQLException;
    void executeQuery(String query);
    void disconnect();

    // ⭐ ترفند سنیور: پیاده‌سازی پیش‌فرض برای AutoCloseable تا try-with-resources به درستی کار کند
    @Override
    default void close() throws Exception {
        disconnect();
    }
}

۲. کلاس DatabaseConnectorFactory.java (قلب پورتابیلیتی)

این کلاس وظیفه دارد بر اساس ورودی، شیء مناسب را بسازد تا کلاس Main هیچ‌وقت درگیر new کردن کلاس‌های خاص نشود.
Java

package org.example;

public class DatabaseConnectorFactory {
    
    // جلوگیری از نمونه‌سازی (Instantiation) کلاس فکتوری
    private DatabaseConnectorFactory() {}

    public static DatabaseConnector getConnector(String dbType) {
        // برنامه‌نویسی تدافعی: مدیریت مقادیر خالی یا Null
        if (dbType == null || dbType.isBlank()) {
            throw new IllegalArgumentException("Database type is missing! Please use -DdbType=oracle or -DdbType=sap");
        }

        // ⭐ ترفند سنیور: استفاده از Switch Expression مدرن جاوا (بسیار تمیزتر از if-else)
        return switch (dbType.trim().toLowerCase()) {
            case "oracle" -> new OracleDatabaseConnector();
            case "sap" -> new SapDatabaseConnector();
            default -> throw new IllegalArgumentException("Unsupported database type: " + dbType);
        };
    }
}

۳. پیاده‌سازی کانکتورها (مستقل و ایزوله)

فایل OracleDatabaseConnector.java:
Java

package org.example;

import java.sql.SQLException;

public class OracleDatabaseConnector implements DatabaseConnector {
    @Override
    public void connect(String url, String username, String password) throws SQLException {
        System.out.println("Connecting to Oracle DB securely at " + url + "...");
    }

    @Override
    public void executeQuery(String query) {
        System.out.println("Executing query on Oracle DB: " + query);
    }

    @Override
    public void disconnect() {
        System.out.println("Disconnecting from Oracle DB...");
    }
}

فایل SapDatabaseConnector.java:
Java

package org.example;

import java.sql.SQLException;

public class SapDatabaseConnector implements DatabaseConnector {
    @Override
    public void connect(String url, String username, String password) throws SQLException {
        System.out.println("Connecting to SAP DB securely at " + url + "...");
    }

    @Override
    public void executeQuery(String query) {
        System.out.println("Executing query on SAP DB: " + query);
    }

    @Override
    public void disconnect() {
        System.out.println("Disconnecting from SAP DB...");
    }
}

۴. کلاس Main.java (نقطه ورود تمیز و داینامیک)

اکنون کلاس اصلی هیچ اطلاعی از Oracle یا SAP ندارد و همه چیز را به Factory می‌سپارد.
Java

package org.example;

public class Main {
    public static void main(String[] args) {
        // دریافت نوع دیتابیس از System Properties (همان -DdbType در دستور اجرای Maven)
        String dbType = System.getProperty("dbType");

        // پارامترهای فرضی دیتابیس
        String url = "jdbc:dummy://localhost:1521/mydb";
        String username = "admin";
        String password = "secure_password";

        try {
            // ⭐ ترفند سنیور: استفاده از try-with-resources. 
            // با این کار حتی اگر کوئری Exception بدهد، متد disconnect (از طریق close) حتماً صدا زده می‌شود!
            try (DatabaseConnector connector = DatabaseConnectorFactory.getConnector(dbType)) {
                
                connector.connect(url, username, password);
                connector.executeQuery("SELECT * FROM USERS");
                
            }
        } catch (IllegalArgumentException e) {
            // مدیریت خطای تنظیمات (مثلاً زمانی که -DdbType ارسال نشده باشد)
            System.err.println("Configuration Error: " + e.getMessage());
        } catch (Exception e) {
            // مدیریت خطاهای دیتابیس
            System.err.println("Database Execution Error: " + e.getMessage());
        }
    }
}
------upgradabilitymanager
package com.example.upgradeability;

import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class UpgradeManager {
    private final List<ModuleVersion> modules = new ArrayList<>();

    public void registerModule(String moduleName, String version, boolean isServer) {
        validateVersionFormat(version); // برنامه‌نویسی تدافعی
        modules.add(new ModuleVersion(moduleName, version, isServer));
    }

    public List<ModuleVersion> getModules() {
        // ⭐ ترفند سنیور: جلوگیری از تغییر لیست توسط کلاس‌های خارجی (Encapsulation)
        return Collections.unmodifiableList(modules);
    }

    public boolean upgradeModule(String moduleName, String newVersion, boolean isServer) {
        validateVersionFormat(newVersion);

        for (ModuleVersion mv : modules) {
            if (mv.getModuleName().equals(moduleName) && mv.isServer() == isServer) {
                // ارتقا فقط در صورتی انجام می‌شود که نسخه جدید، بزرگتر از نسخه فعلی باشد
                if (compareVersions(newVersion, mv.getVersion()) > 0) {
                    mv.setVersion(newVersion);
                    return true;
                }
                return false; // ماژول پیدا شد اما نسخه جدیدتر نبود
            }
        }
        return false; // ماژول اصلاً پیدا نشد
    }

    // ⭐ مقایسه کاملاً ایمن نسخه‌ها (Semantic Versioning)
    private int compareVersions(String v1, String v2) {
        String[] parts1 = v1.split("\\.");
        String[] parts2 = v2.split("\\.");
        int length = Math.max(parts1.length, parts2.length);

        for (int i = 0; i < length; i++) {
            int n1 = i < parts1.length ? Integer.parseInt(parts1[i]) : 0;
            int n2 = i < parts2.length ? Integer.parseInt(parts2[i]) : 0;
            
            if (n1 != n2) {
                // ⭐ ترفند سنیور: استفاده از Integer.compare به جای (n1 - n2) برای جلوگیری از باگ پنهان Integer Overflow
                return Integer.compare(n1, n2); 
            }
        }
        return 0;
    }

    // اعتبارسنجی فرمت نسخه با Regex
    private void validateVersion(String version) {
        if (version == null || !version.matches("\\d+(\\.\\d+)*")) {
            throw new IllegalArgumentException("Invalid version format. Expected format like '1.0.0'");
        }
    }
}
------------------
interserviceapiintegration


import java.util.Optional;

public class ServiceA {
    
    // ⭐ ترفند سنیور: استفاده از Optional برای نشان دادن اینکه داده ممکن است در دسترس نباشد
    public Optional<String> getData() {
        // شبیه‌سازی دریافت داده از یک منبع داخلی (مثلاً دیتابیس یا فایل)
        String internalData = "raw_internal_data_2026";
        return Optional.of(internalData);
    }
}

۲. فایل ServiceB.java (پردازشگر داده)

طبق خواسته مسأله، متد باید نتیجه را "برگرداند" تا در کلاس اصلی چاپ شود. این یعنی ما اصل تفکیک مسئولیت‌ها (SRP) را رعایت کرده و چاپ کنسول را از منطق پردازش جدا می‌کنیم.
Java

package com.example;

public class ServiceB {
    
    // تغییر خروجی از void به String
    public String processData(String data) {
        // برنامه‌نویسی تدافعی (Defensive Programming): بررسی ورودی‌های نامعتبر
        if (data == null || data.isBlank()) {
            throw new IllegalArgumentException("Data cannot be null or empty for processing");
        }
        
        // شبیه‌سازی پردازش داده‌های بیزینسی
        return "PROCESSED_[" + data.toUpperCase() + "]";
    }
}


Java

package com.example;

public class Application {
    public static void main(String[] args) {
        ServiceA serviceA = new ServiceA();
        ServiceB serviceB = new ServiceB();

        System.out.println("--- Starting Internal API Integration ---");

        // ⭐ ترفند سنیور: استفاده از متدهای Functional برای پردازش زنجیره‌ای و ایمن
        serviceA.getData()
                .map(serviceB::processData) // اگر داده‌ای بود، آن را به ServiceB پاس بده
                .ifPresentOrElse(
                        result -> System.out.println("✅ Final Output: " + result), // چاپ در صورت موفقیت
                        () -> System.err.println("❌ Error: No data received from Service A") // خطا در صورت خالی بودن
                );
    }
}

--------------------------------



secureinputvalidator




package com.example;

import java.util.Scanner;
import java.util.regex.Pattern;

public class SecureInputValidator {
    
    // ⭐ ترفند سنیور: کامپایل کردن پترن به صورت استاتیک و نهایی (یک بار برای همیشه)
    // این پترن هم کاراکترهای مجاز و هم طول (۳ تا ۳۰) را به صورت همزمان چک می‌کند.
    private static final Pattern USERNAME_PATTERN = Pattern.compile("^[a-zA-Z0-9_]{3,30}$");

    public static void main(String[] args) {
        // مدیریت ایمن منابع با try-with-resources
        try (Scanner scanner = new Scanner(System.in)) {
            System.out.println("Enter your username:");
            
            // برنامه‌نویسی تدافعی: حذف فاصله‌های اضافی احتمالی در ابتدا و انتها
            String username = scanner.nextLine().trim(); 

            if (validateUsername(username)) {
                System.out.println("✅ Username is valid: " + username);
            } else {
                System.out.println("❌ Invalid username! Must be 3-30 characters and contain only letters, numbers, and underscores.");
            }
        }
    }

    public static boolean validateUsername(String username) {
        // Fail-Fast: اگر ورودی null بود، بلافاصله رد می‌شود تا از NullPointerException جلوگیری شود
        if (username == null) {
            return false;
        }
        
        // استفاده از پترنِ از پیش کامپایل شده برای حداکثر سرعت
        return USERNAME_PATTERN.matcher(username).matches();
    }
}
-----------------------------------------priorityqueueperformance
package com.example.priorityqueue;

import java.util.PriorityQueue;

public class FastPriorityQueue {
    
    // ⭐ ترفند سنیور ۱: استفاده از کلاس استاندارد PriorityQueue که زمان درج و حذف در آن O(log N) است.
    // ⭐ ترفند سنیور ۲: تنظیم ظرفیت اولیه (Initial Capacity) برای جلوگیری از Overhead تغییر اندازه آرایه.
    private final PriorityQueue<Integer> data = new PriorityQueue<>(2_000_000);

    public void add(int value) {
        data.add(value);
    }

    public Integer poll() {
        // متد poll در صف اولویت، کوچکترین عنصر را برداشته و ساختار درخت را در O(log N) ترمیم می‌کند.
        return data.poll();
    }

    public boolean isEmpty() {
        return data.isEmpty();
    }
}

۲. کلاس PerformanceAnalyzer.java (تست استاندارد و تمیز)

کدهای زائد مانند System.gc() و Thread.sleep که باعث اختلال در اندازه‌گیری واقعی زمان می‌شدند، حذف شده‌اند. یک صف اولویت با ایندکس کار نمی‌کند، بلکه تا زمان خالی شدن، متد poll را صدا می‌زند.
Java

package com.example.priorityqueue;

import java.util.Random;

public class PerformanceAnalyzer {
    private static final int NUMBER_OF_ELEMENTS = 2_000_000;

    public void run() {
        FastPriorityQueue pq = new FastPriorityQueue();
        Random random = new Random(42); // Seed ثابت برای تست یکسان

        System.out.println("Starting high-performance test for " + NUMBER_OF_ELEMENTS + " elements...");

        // ۱. تست زمان افزودن (Add)
        long startTime = System.currentTimeMillis();
        for (int i = 0; i < NUMBER_OF_ELEMENTS; i++) {
            pq.add(random.nextInt());
        }
        long afterAdd = System.currentTimeMillis();

        // ۲. تست زمان استخراج بالاترین اولویت (Poll)
        while (!pq.isEmpty()) {
            pq.poll();
        }
        long afterPoll = System.currentTimeMillis();

        // چاپ نتایج
        System.out.println("Add time: " + (afterAdd - startTime) + " ms");
        System.out.println("Poll time: " + (afterPoll - afterAdd) + " ms");
        System.out.println("Total Process: " + (afterPoll - startTime) + " ms");
    }
}

۳. کلاس PriorityQueueApp.java (بدون تغییر)
Java

package com.example.priorityqueue;

public class PriorityQueueApp {
    public static void main(String[] args) {
        PerformanceAnalyzer analyzer = new PerformanceAnalyzer();
        analyzer.run();
    }
}
------------------------------robustfiledownloader
kage org.example;

import java.io.File;
import java.io.InputStream;
import java.io.RandomAccessFile;
import java.net.HttpURLConnection;
import java.net.URL;

public class RobustFileDownloader {
    private static final int MAX_RETRY = 5;
    private static final int BUFFER_SIZE = 8192; // 8KB buffer is standard for network operations
    private static final long RETRY_DELAY_MS = 2000;

    private final String fileUrl;
    private final File destinationFile;

    public RobustFileDownloader(String fileUrl, String destinationPath) {
        this.fileUrl = fileUrl;
        this.destinationFile = new File(destinationPath);
    }

    public static void main(String[] args) {
        if (args.length != 2) {
            System.err.println("Usage: java RobustFileDownloader <file_url> <destination_path>");
            System.exit(1);
        }
        
        System.out.println("Initializing Robust Downloader...");
        RobustFileDownloader downloader = new RobustFileDownloader(args[0], args[1]);
        
        try {
            downloader.downloadFile();
        } catch (Exception e) {
            System.err.println("❌ Fatal Error: Download failed permanently -> " + e.getMessage());
            System.exit(1);
        }
    }

    public void downloadFile() throws Exception {
        int retryCount = 0;
        
        while (retryCount < MAX_RETRY) {
            try {
                // ۱. محاسبه اینکه تا الان چقدر دانلود شده است
                long downloadedBytes = destinationFile.exists() ? destinationFile.length() : 0;
                
                System.out.printf("Attempt %d/%d - Connecting... (Resuming from byte: %d)%n", 
                        (retryCount + 1), MAX_RETRY, downloadedBytes);

                URL url = new URL(fileUrl);
                HttpURLConnection connection = (HttpURLConnection) url.openConnection();
                
                // ⭐ ترفند سنیور: اضافه کردن هدر Range برای از سرگیری دانلود (Resume)
                if (downloadedBytes > 0) {
                    connection.setRequestProperty("Range", "bytes=" + downloadedBytes + "-");
                }
                
                // تایم‌اوت‌های منطقی برای جلوگیری از هنگ کردن برنامه
                connection.setConnectTimeout(5000);
                connection.setReadTimeout(10000);

                int responseCode = connection.getResponseCode();

                // بررسی کدهای موفق: 200 (شروع از صفر) یا 206 (موفقیت در از سرگیری)
                if (responseCode == HttpURLConnection.HTTP_OK || responseCode == HttpURLConnection.HTTP_PARTIAL) {
                    
                    // بررسی اینکه آیا فایل قبلاً کامل دانلود شده است؟
                    long contentLength = connection.getContentLengthLong();
                    if (contentLength == 0 && responseCode == HttpURLConnection.HTTP_PARTIAL) {
                        System.out.println("✅ File is already fully downloaded!");
                        return;
                    }

                    // ۲. شروع فرآیند دانلود و نوشتن روی هارد
                    processDownloadStream(connection.getInputStream(), downloadedBytes);
                    
                    System.out.println("✅ Download completed successfully.");
                    return; // خروج موفقیت‌آمیز از حلقه

                } else if (responseCode == 416) { // Requested Range Not Satisfiable
                    System.out.println("✅ File is already fully downloaded (Range out of bounds).");
                    return;
                } else {
                    throw new IOException("Server returned HTTP response code: " + responseCode);
                }

            } catch (IOException e) {
                retryCount++;
                System.err.println("⚠️ Network error occurred: " + e.getMessage());
                
                if (retryCount >= MAX_RETRY) {
                    throw new Exception("Exceeded maximum retries. Aborting.");
                }
                
                System.out.println("Waiting " + (RETRY_DELAY_MS / 1000) + " seconds before retrying...");
                Thread.sleep(RETRY_DELAY_MS);
            }
        }
    }

    // ⭐ ترفند سنیور: جدا کردن منطق Stream Processing برای رعایت اصل SRP
    private void processDownloadStream(InputStream inputStream, long startByte) throws IOException {
        
        // استفاده از RandomAccessFile در حالت "rw" (Read/Write)
        try (RandomAccessFile raf = new RandomAccessFile(destinationFile, "rw");
             InputStream in = inputStream) {
            
            // پرش به نقطه‌ای که قبلاً دانلود شده تا داده‌ها اوررایت نشوند
            raf.seek(startByte);

            byte[] buffer = new byte[BUFFER_SIZE];
            int bytesRead;
            long currentTotal = startByte;

            System.out.println("⬇️ Downloading data...");
            
            // خواندن از اینترنت و نوشتن در فایل به صورت تکه‌تکه (Chunked)
            while ((bytesRead = in.read(buffer)) != -1) {
                raf.write(buffer, 0, bytesRead);
                currentTotal += bytesRead;
                
                // در پروژه‌های واقعی اینجا می‌توانید درصد دانلود را محاسبه و چاپ کنید
            }
        }
    }
}

robustFiledownloader
package RobustFileDownloader;

import java.io.IOException;
import java.io.InputStream;
import java.io.RandomAccessFile;
import java.net.HttpURLConnection;
import java.net.URL;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.nio.file.StandardOpenOption;

public class FileDownloader {
    private static final int BUFFER_SIZE = 8192; // بافر 8KB برای پرفورمنس بهتر I/O

    public void download(String fileURL, String outputFile) throws IOException {
        Path targetPath = Paths.get(outputFile);
        Path progressPath = Paths.get(outputFile + ".progress");

        long downloadedBytes = getProgress(progressPath);

        HttpURLConnection connection = (HttpURLConnection) new URL(fileURL).openConnection();
        // جلوگیری از فریز شدن برنامه در صورت قطعی اینترنت
        connection.setConnectTimeout(10000); 
        connection.setReadTimeout(10000);
        connection.setRequestProperty("Range", "bytes=" + downloadedBytes + "-");

        int responseCode = connection.getResponseCode();

        // هندل کردن لبه مرزی: اگر فایل قبلاً کامل دانلود شده باشد، سرور خطای 416 می‌دهد
        if (responseCode == 416) {
            System.out.println("File is already fully downloaded.");
            Files.deleteIfExists(progressPath);
            return;
        }

        if (responseCode != HttpURLConnection.HTTP_PARTIAL && responseCode != HttpURLConnection.HTTP_OK) {
            throw new IOException("Server rejected download. HTTP Code: " + responseCode);
        }

        // استفاده از try-with-resources برای بستن ایمن منابع
        try (InputStream in = connection.getInputStream();
             RandomAccessFile out = new RandomAccessFile(targetPath.toFile(), "rw")) {

            out.seek(downloadedBytes);
            byte[] buffer = new byte[BUFFER_SIZE];
            int bytesRead;

            while ((bytesRead = in.read(buffer)) != -1) {
                out.write(buffer, 0, bytesRead);
                downloadedBytes += bytesRead;
                // ذخیره ایمن پیشرفت در هر چرخه
                saveProgress(progressPath, downloadedBytes); 
            }

            System.out.println("Download completed successfully.");
            Files.deleteIfExists(progressPath); // حذف فایل وضعیت پس از اتمام کار

        } finally {
            connection.disconnect();
        }
    }

    // خواندن فایل وضعیت با مدیریت خطای اصولی
    private long getProgress(Path progressPath) {
        try {
            if (Files.exists(progressPath)) {
                return Long.parseLong(Files.readString(progressPath).trim());
            }
        } catch (Exception e) {
            System.err.println("Failed to read progress file. Starting from 0.");
        }
        return 0;
    }

    // ذخیره وضعیت روی دیسک فیزیکی
    private void saveProgress(Path progressPath, long bytes) throws IOException {
        Files.writeString(
            progressPath, 
            String.valueOf(bytes), 
            StandardOpenOption.CREATE, 
            StandardOpenOption.TRUNCATE_EXISTING, 
            StandardOpenOption.SYNC // <-- نکته کلیدی سنیور!
        );
    }
}
----------------------------------

performancetunningapp
package org.example;

public class PerformanceTuningApp {
    public static void main(String[] args) {
        long start = System.currentTimeMillis();

        // تغییر اول: استفاده از long برای جلوگیری از Integer Overflow
        long sum = 0; 

        // تغییر دوم: به جای پیمایش تک‌تک اعداد، با گام‌های 7 تایی جلو می‌رویم!
        // این کار 85% از پردازش حلقه را قبل از شروع حذف می‌کند (از 10 میلیون به 1.4 میلیون)
        for (int i = 7; i <= 10_000_000; i += 7) {
            if (isSpecialNumberOptimized(i)) {
                sum += i;
            }
        }

        long end = System.currentTimeMillis();
        System.out.println("Sum of special numbers: " + sum);
        System.out.println("Time elapsed: " + (end - start) + " ms");
    }

    // تغییر سوم: استفاده از ریاضیات خالص به جای تبدیل به String
    private static boolean isSpecialNumberOptimized(int n) {
        // چون حلقه اصلی با گام‌های 7 تایی می‌رود، دیگر نیازی به چک کردن n % 7 == 0 نیست.
        
        int digitSum = 0;
        while (n > 0) {
            digitSum += n % 10; // رقم آخر را می‌گیریم
            n /= 10;            // رقم آخر را حذف می‌کنیم
        }
        
        return digitSum % 5 == 0;
    }
}
-----------------
 # DatabaseEncryptionAndAuthChallenge 
 package com.example;

import javax.crypto.Cipher;
import javax.crypto.spec.GCMParameterSpec;
import javax.crypto.spec.SecretKeySpec;
import java.nio.ByteBuffer;
import java.security.SecureRandom;
import java.util.Base64;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class RemoteAuthenticator {
    // استفاده از ConcurrentHashMap برای Thread-Safety در سیستم‌های همزمان
    private static final Map<String, String> tokens = new ConcurrentHashMap<>();

    // کلید ثابت و ایمن 256-بیت (طبق خواسته چالش) 
    // نکته سنیور: در پروداکشن این کلید از Environment Variables خوانده می‌شود.
    private static final byte[] STATIC_KEY = "MySuperSecretKey123456789012345".getBytes();
    private static final SecretKeySpec SECRET_KEY = new SecretKeySpec(STATIC_KEY, "AES");
    
    private static final int GCM_IV_LENGTH = 12;
    private static final int GCM_TAG_LENGTH = 128;
    private static final String ALGORITHM = "AES/GCM/NoPadding";

    // --- چالش 2: اعتبارسنجی دقیق توکن ---
    private static void validateToken(String token) {
        if (token == null || token.trim().isEmpty()) {
            throw new IllegalArgumentException("Token cannot be null or empty.");
        }
        if (token.length() < 16) {
            throw new IllegalArgumentException("Token length must be at least 16 characters for security.");
        }
    }

    public static boolean authenticate(String token) {
        try {
            validateToken(token);
            return tokens.containsKey(token);
        } catch (IllegalArgumentException e) {
            return false;
        }
    }

    public static void addToken(String token, String username) {
        validateToken(token);
        if (username == null || username.trim().isEmpty()) {
            throw new IllegalArgumentException("Username cannot be null or empty.");
        }
        tokens.put(token, username);
    }

    // --- چالش 1: رمزگذاری اصولی AES/GCM ---
    public String encryptPassword(String password) throws Exception {
        byte[] iv = new byte[GCM_IV_LENGTH];
        new SecureRandom().nextBytes(iv); // IV باید تصادفی باشد

        Cipher cipher = Cipher.getInstance(ALGORITHM);
        GCMParameterSpec parameterSpec = new GCMParameterSpec(GCM_TAG_LENGTH, iv);
        cipher.init(Cipher.ENCRYPT_MODE, SECRET_KEY, parameterSpec);

        byte[] cipherText = cipher.doFinal(password.getBytes());

        // الصاق IV به ابتدای دیتای رمزنگاری شده (Best Practice)
        ByteBuffer byteBuffer = ByteBuffer.allocate(iv.length + cipherText.length);
        byteBuffer.put(iv);
        byteBuffer.put(cipherText);

        return Base64.getEncoder().encodeToString(byteBuffer.array());
    }

    // متد رمزگشایی برای لاگین
    public String decryptPassword(String encryptedData) throws Exception {
        byte[] cipherMessage = Base64.getDecoder().decode(encryptedData);

        // استخراج IV از ابتدای رشته
        byte[] iv = new byte[GCM_IV_LENGTH];
        System.arraycopy(cipherMessage, 0, iv, 0, iv.length);

        // استخراج دیتای رمزنگاری شده
        int cipherTextLength = cipherMessage.length - iv.length;
        byte[] cipherText = new byte[cipherTextLength];
        System.arraycopy(cipherMessage, iv.length, cipherText, 0, cipherTextLength);

        Cipher cipher = Cipher.getInstance(ALGORITHM);
        GCMParameterSpec parameterSpec = new GCMParameterSpec(GCM_TAG_LENGTH, iv);
        cipher.init(Cipher.DECRYPT_MODE, SECRET_KEY, parameterSpec);

        byte[] plainText = cipher.doFinal(cipherText);
        return new String(plainText);
    }

    // متد کمکی برای مقایسه رمز در زمان لاگین
    public boolean checkPassword(String plainPassword, String encryptedPasswordFromDb) {
        try {
            String decrypted = decryptPassword(encryptedPasswordFromDb);
            return decrypted.equals(plainPassword);
        } catch (Exception e) {
            return false;
        }
    }
}

2. فایل Main.java

در این فایل، try-with-resources را اعمال می‌کنیم و منطق مقایسه را اصلاح می‌کنیم.
Java

package com.example;

import java.sql.*;
import java.util.Scanner;
import java.util.UUID;

public class Main {
    public static void main(String[] args) {
        RemoteAuthenticator remoteAuthenticator = new RemoteAuthenticator();

        // استفاده از try-with-resources برای جلوگیری از نشت حافظه و کانکشن
        try (Connection conn = DriverManager.getConnection("jdbc:h2:mem:testdb", "sa", "");
             Statement stmt = conn.createStatement();
             Scanner scanner = new Scanner(System.in)) {

            // اضافه کردن قید UNIQUE به username
            stmt.execute("CREATE TABLE users (id INT AUTO_INCREMENT PRIMARY KEY, username VARCHAR(255) UNIQUE, password VARCHAR(255))");

            System.out.println("1. Register\n2. Login");
            int choice = Integer.parseInt(scanner.nextLine());

            if (choice == 1) {
                System.out.print("Enter username: ");
                String username = scanner.nextLine();
                System.out.print("Enter password: ");
                String password = scanner.nextLine();

                // رمزگذاری رمز عبور قبل از ذخیره
                String encryptedPassword = remoteAuthenticator.encryptPassword(password);

                try (PreparedStatement ps = conn.prepareStatement("INSERT INTO users (username, password) VALUES (?, ?)")) {
                    ps.setString(1, username);
                    ps.setString(2, encryptedPassword);
                    ps.executeUpdate();
                    System.out.println("User registered successfully.");
                } catch (SQLIntegrityConstraintViolationException e) {
                    System.out.println("Error: Username already exists.");
                }

            } else if (choice == 2) {
                System.out.print("Enter username: ");
                String username = scanner.nextLine();
                System.out.print("Enter password: ");
                String password = scanner.nextLine();

                // بهینه‌سازی سنیور: فقط یوزرنیم را سرچ می‌کنیم، صحت پسورد در جاوا چک می‌شود
                try (PreparedStatement ps = conn.prepareStatement("SELECT password FROM users WHERE username = ?")) {
                    ps.setString(1, username);
                    try (ResultSet rs = ps.executeQuery()) {
                        if (rs.next()) {
                            String dbEncryptedPassword = rs.getString("password");
                            
                            // بررسی صحت رمز عبور
                            if (remoteAuthenticator.checkPassword(password, dbEncryptedPassword)) {
                                System.out.println("Login successful.");
                                
                                // تولید توکن استاندارد و ذخیره آن
                                String token = UUID.randomUUID().toString().replace("-", "");
                                RemoteAuthenticator.addToken(token, username);
                                System.out.println("Auth Token Generated: " + token);
                            } else {
                                System.out.println("Login failed: Incorrect password.");
                            }
                        } else {
                            System.out.println("Login failed: User not found.");
                        }
                    }
                }
            }
        } catch (Exception e) {
            System.err.println("An application error occurred: " + e.getMessage());
        }
    }
}


---------------
crossplatformfileseperator
package org.example;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class CrossPlatformFileSeparator {

    public static void main(String[] args) {
        String directory = "test_dir";
        String fileName = "sample.txt";

        // ۱. استفاده از Path و resolve به جای چسباندن رشته‌ها
        Path directoryPath = Path.of(directory);
        Path filePath = directoryPath.resolve(fileName);

        try {
            // ۲. ایجاد دایرکتوری‌ها به صورت امن
            Files.createDirectories(directoryPath);

            // ۳. نوشتن در فایل با استفاده از متدهای بهینه‌شده NIO.2
            Files.writeString(filePath, "Hello, World!");

            System.out.println("File successfully created at: " + filePath.toAbsolutePath());

        } catch (IOException e) {
            // ۴. مدیریت خطای اصولی به جای e.printStackTrace()
            System.err.println("Failed to create or write to the file. Reason: " + e.getMessage());
            // در پروژه‌های واقعی اینجا از Logger (مثل SLF4J) استفاده می‌شود.
        }
    }
}
---------------------------

arraysumperformancetunning
package ArraySumPerformanceTuning;

import java.util.ArrayList;
import java.util.List;
import java.util.Random;
import java.util.concurrent.Callable;
import java.util.concurrent.ExecutionException;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

public class Main {
    public static void main(String[] args) {
        int size = 200_000_000;
        int[] numbers = new int[size];
        Random random = new Random(42);
        for (int i = 0; i < size; i++) {
            numbers[i] = random.nextInt(100);
        }

        // گرم کردن JIT Compiler (Warm-up) برای بنچمارک دقیق‌تر
        sumOptimized(numbers); 

        long start = System.currentTimeMillis();
        long sum = sumOptimized(numbers);
        long end = System.currentTimeMillis();
        
        System.out.println("Sum: " + sum);
        System.out.println("Time: " + (end - start) + " ms");
    }

    /**
     * راه حل بهینه: استفاده از Manual Chunking و Java 21 AutoCloseable Executor
     */
    public static long sumOptimized(int[] numbers) {
        int cores = Runtime.getRuntime().availableProcessors();
        
        // استفاده از بلوک try-with-resources برای Executor (ویژگی مدرن جاوا)
        try (ExecutorService executor = Executors.newFixedThreadPool(cores)) {
            int chunkSize = (numbers.length + cores - 1) / cores;
            List<Callable<Long>> tasks = new ArrayList<>(cores);

            for (int i = 0; i < cores; i++) {
                final int start = i * chunkSize;
                final int end = Math.min(start + chunkSize, numbers.length);
                
                tasks.add(() -> {
                    long localSum = 0; // استفاده از متغیر محلی (Stack) برای جلوگیری از False Sharing
                    // این حلقه ساده به شدت توسط JIT (Auto-Vectorization) بهینه می‌شود
                    for (int j = start; j < end; j++) {
                        localSum += numbers[j];
                    }
                    return localSum;
                });
            }

            long totalSum = 0;
            // اجرای موازی تمام Task ها و تجمیع نتایج
            for (Future<Long> future : executor.invokeAll(tasks)) {
                totalSum += future.get();
            }
            return totalSum;

        } catch (InterruptedException | ExecutionException e) {
            Thread.currentThread().interrupt();
            throw new RuntimeException("Error calculating sum", e);
        }
    }
}
--------------------------------
 
 threadsafedataaggregator
 package com.example.aggregator;

import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.LongAdder;
import java.util.stream.Collectors;

public class DataAggregator {
    // ⭐ ترفند سنیور: استفاده از LongAdder که مخصوص شمارش‌های سنگینِ همزمان (High-Concurrency) طراحی شده است
    private final ConcurrentHashMap<String, LongAdder> dataMap = new ConcurrentHashMap<>();

    public void aggregate(String key, long value) {
        // متد computeIfAbsent تضمین می‌کند که برای هر کلید فقط یک بار LongAdder ساخته شود
        // و سپس متد add به صورت کاملاً غیرمسدودکننده (Non-blocking) و توزیع‌شده مقدار را اضافه می‌کند
        dataMap.computeIfAbsent(key, k -> new LongAdder()).add(value);
    }

    public Map<String, Long> getAll() {
        // ⭐ ترفند سنیور: جلوگیری از نشت ارجاع (Reference Leak) و حفظ Encapsulation
        // تبدیل LongAdder به primitive long و برگرداندن یک Map غیرقابل تغییر (Unmodifiable)
        return dataMap.entrySet().stream()
                .collect(Collectors.toUnmodifiableMap(
                        Map.Entry::getKey,
                        e -> e.getValue().sum()
                ));
    }
}

۲. فایل Main.java (تست استاندارد و مدرن)

برای اینکه تفاوت پرفورمنس را به درستی درک کنید، Main را با استانداردهای مدرن جاوا (ThreadLocalRandom و ExecutorService) بازنویسی می‌کنیم.
Java

package com.example.aggregator;

import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.ThreadLocalRandom;

public class Main {
    public static void main(String[] args) {
        DataAggregator aggregator = new DataAggregator();
        int threads = 20;
        int iterations = 100_000;

        System.out.println("Starting aggregation with " + threads + " threads...");
        long start = System.currentTimeMillis();

        // مدیریت ایمن تردها با استفاده از try-with-resources (ویژگی جاوا 19+)
        // این بلوک به صورت خودکار منتظر تمام شدن (shutdown و awaitTermination) وظایف می‌ماند
        try (ExecutorService executor = Executors.newFixedThreadPool(threads)) {
            for (int i = 0; i < threads; i++) {
                executor.submit(() -> {
                    // ⭐ ترفند سنیور: استفاده از ThreadLocalRandom به جای Random مشترک
                    // این کار سرعت تولید اعداد تصادفی در محیط چندنخی را ده‌ها برابر می‌کند
                    ThreadLocalRandom random = ThreadLocalRandom.current();
                    for (int j = 0; j < iterations; j++) {
                        String key = "key" + random.nextInt(10);
                        aggregator.aggregate(key, 1);
                    }
                });
            }
        }

        long end = System.currentTimeMillis();
        System.out.println("Aggregation completed in: " + (end - start) + " ms");
        System.out.println("Final Data: " + aggregator.getAll());
    }
}
------------------------------ThreadedAsyncProcessor
package com.example;

import java.util.List;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class ThreadedAsyncProcessor {

    public List<Integer> processNumbers(List<Integer> numbers) {
        // برنامه‌نویسی تدافعی: مدیریت ورودی‌های خالی
        if (numbers == null || numbers.isEmpty()) {
            return List.of();
        }

        // ⭐ ترفند سنیور ۱: محاسبه داینامیک تعداد تردها بر اساس هسته‌های CPU یا اندازه لیست
        int poolSize = Math.min(numbers.size(), Runtime.getRuntime().availableProcessors() * 2);

        // ⭐ ترفند سنیور ۲: استفاده از try-with-resources برای ExecutorService
        // این کار به طور خودکار در انتهای بلوک، متد close() را صدا می‌زند که 
        // منتظر اتمام تمام تسک‌ها مانده و سپس ThreadPool را به صورت ایمن خاموش می‌کند.
        try (ExecutorService executor = Executors.newFixedThreadPool(poolSize)) {

            // ۱. ساخت و ارسال وظایف (Tasks) به صورت موازی با Stream API
            List<CompletableFuture<Integer>> futures = numbers.stream()
                    .map(num -> CompletableFuture.supplyAsync(() -> processSingle(num), executor))
                    .toList();

            // ۲. منتظر ماندن برای اتمام همه پردازش‌ها به صورت کاملاً همزمان (بدون انسداد متوالی)
            CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();

            // ۳. استخراج و جمع‌آوری نتایج نهایی
            // متد join() به جای get() استفاده شده تا نیازی به catch کردن Exceptionهای چک‌شده (Checked) نباشد
            return futures.stream()
                    .map(CompletableFuture::join)
                    .toList();
        } 
        // هیچ نیازی به نوشتن کدهای پیچیده برای shutdown نیست!
    }

    private Integer processSingle(Integer number) {
        // شبیه‌سازی یک عملیات زمان‌بر (برای درک بهتر پردازش موازی در تست)
        try {
            Thread.sleep(100);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt(); // احیای وضعیت وقفه (Best Practice)
        }
        return number * 2;
    }
}

۲. فایل Main.java (برای تست استاندارد)
Java

package com.example;

import java.util.List;

public class Main {
    public static void main(String[] args) {
        ThreadedAsyncProcessor processor = new ThreadedAsyncProcessor();
        
        // یک لیست طولانی‌تر برای تست واقعی پردازش موازی
        List<Integer> input = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

        System.out.println("Starting parallel processing...");
        long start = System.currentTimeMillis();

        List<Integer> output = processor.processNumbers(input);

        long end = System.currentTimeMillis();
        
        System.out.println("✅ Output: " + output);
        System.out.println("⏱️ Time taken: " + (end - start) + " ms");
    }
}
----------------------------------------------


regionbasedstorage
package com.example.RegionBasedDataStorage;

import java.util.*;

public class DataStorageService {
    
    // ⭐ ترفند سنیور ۱: استفاده از EnumMap برای بالاترین پرفورمنس ممکن
    // ⭐ ترفند سنیور ۲: استفاده از Set به جای List برای جستجوی فوق‌سریع (O(1) بجای O(N))
    private final Map<Region, Set<String>> dataCenters;
    private final Map<String, List<String>> storage;

    public DataStorageService() {
        // ایجاد تنظیمات تغییرناپذیر (Immutable) با استفاده از ویژگی‌های مدرن جاوا
        Map<Region, Set<String>> dcMap = new EnumMap<>(Region.class);
        dcMap.put(Region.EU, Set.of("EU-DC1", "EU-DC2"));
        dcMap.put(Region.US, Set.of("US-DC1"));
        dcMap.put(Region.ASIA, Set.of("ASIA-DC1"));
        
        // قفل کردن مپ برای جلوگیری از تغییرات تصادفی در زمان اجرا
        this.dataCenters = Collections.unmodifiableMap(dcMap);
        this.storage = new HashMap<>();
    }

    public void storeData(User user, String data, String dataCenter) {
        // برنامه‌نویسی تدافعی (Fail-Fast)
        if (user == null || dataCenter == null) {
            System.err.println("❌ Error: User or DataCenter cannot be null.");
            return;
        }

        // ۱. دریافت دیتاسنترهای مجاز *فقط* برای منطقه همین کاربر
        Set<String> allowedDataCenters = dataCenters.getOrDefault(user.getRegion(), Collections.emptySet());

        // ۲. اعتبارسنجی امنیتی منطقه (Region-based Security) با یک contains ساده و فوق‌سریع
        if (!allowedDataCenters.contains(dataCenter)) {
            // استفاده از printf برای خوانایی بهتر لاگ‌ها
            System.err.printf("🚨 Security Alert: User '%s' (Region: %s) is strictly PROHIBITED from storing data in '%s'.%n", 
                    user.getName(), user.getRegion(), dataCenter);
            return;
        }

        // ۳. ذخیره‌سازی داده
        storage.computeIfAbsent(dataCenter, k -> new ArrayList<>()).add(user.getName() + ":" + data);
        System.out.printf("✅ Success: Data stored for user '%s' in '%s'.%n", user.getName(), dataCenter);
    }

    public void printAllStorage() {
        System.out.println("\n--- 🗄️ Current Storage State ---");
        // ⭐ ترفند سنیور ۳: استفاده از forEach و لامبدا برای خوانایی بهتر
        storage.forEach((dc, records) -> {
            System.out.println("DataCenter: " + dc);
            records.forEach(record -> System.out.println("\t-> " + record));
        });
    }
}
-------------------------------

javaobjecrdisposal


کدی ک

package com.example.gc;

public class DummyResource implements AutoCloseable {
    private boolean closed = false;

    public void doWork() {
        // برنامه‌نویسی تدافعی: جلوگیری از استفاده پس از بسته‌شدن
        if (closed) {
            throw new IllegalStateException("Cannot work: DummyResource is already closed.");
        }
        System.out.println("Working with dummy resource");
    }

    @Override
    public void close() {
        closed = true;
        System.out.println("Dummy resource closed");
    }
}

۲. فایل ResourceHolder.java (مدیر ارشد منابع)

این کلاس مالک منابع است و خودش باید وظیفه آزادسازی آن‌ها را (به جای کلاس Main) بر عهده بگیرد.
Java

package com.example.gc;

public class ResourceHolder implements AutoCloseable {
    // تخصیص ۱۰۰ مگابایت حافظه در Heap
    private byte[] largeBuffer = new byte[100 * 1024 * 1024];
    private final DummyResource dummyResource;
    private boolean disposed = false;

    public ResourceHolder() {
        // کپسوله‌سازی حفظ می‌شود: این کلاس خودش منبع را می‌سازد و مدیریت می‌کند
        this.dummyResource = new DummyResource();
    }

    public void useResource() {
        if (disposed) {
            throw new IllegalStateException("Cannot use resource: ResourceHolder is already disposed.");
        }
        dummyResource.doWork();
    }

    // ⭐ ترفند سنیور: پیاده‌سازی صحیح close به جای متد منسوخ‌شده finalize
    @Override
    public void close() {
        if (!disposed) {
            try {
                // ۱. بستن منابع داخلی
                if (dummyResource != null) {
                    dummyResource.close();
                }
            } finally {
                // ۲. کمک به Garbage Collector با رهاسازی سریع رفرنس‌های سنگین
                largeBuffer = null;
                disposed = true;
                System.out.println("ResourceHolder disposed and 100MB memory freed.");
            }
        }
    }
}

۳. فایل JavaObjectDisposalAndGC.java (نقطه ورود)

کلاس اصلی فقط از try-with-resources برای شیء اصلی استفاده می‌کند.
Java

package com.example.gc;

public class JavaObjectDisposalAndGC {
    public static void main(String[] args) throws InterruptedException {
        System.out.println("--- Starting Resource Management Process ---");

        // شبیه‌سازی ایجاد ۵ شیء سنگین (هر کدام ۱۰۰ مگابایت)
        for (int i = 0; i < 5; i++) {
            System.out.println("\nIteration " + (i + 1) + ":");
            
            // ⭐ ترفند سنیور: استفاده از try-with-resources برای مدیر اصلی منابع
            // با رسیدن به انتهای این بلوک، متد close به صورت تضمینی (حتی در صورت Exception) صدا زده می‌شود.
            try (ResourceHolder holder = new ResourceHolder()) {
                holder.useResource();
            } 
        }

        System.out.println("\n--- Requesting Garbage Collection ---");
        System.gc(); // پیشنهاد به JVM برای پاکسازی رم (هرچند با null کردن largeBuffer، رم خیلی زودتر آزاد می‌شود)
        
        Thread.sleep(2000);
        System.out.println("Finished gracefully.");
    }
}

----------------------



javafieldlevelauthorization
package com.example.JavaFieldLevelAuthorization;

public enum Role {
    ADMIN(true), 
    MANAGER(true), 
    USER(false),
    GUEST(false); // اضافه شدن نقش‌های جدید، امنیت سیستم را به خطر نمی‌اندازد

    private final boolean hasElevatedPrivileges;

    Role(boolean hasElevatedPrivileges) {
        this.hasElevatedPrivileges = hasElevatedPrivileges;
    }

    public boolean hasElevatedPrivileges() {
        return hasElevatedPrivileges;
    }
}

۲. فایل User.java (استفاده از Record برای داده‌های غیرقابل تغییر)

در جاوا ۲۱، برای کلاس‌هایی که فقط نقش حامل داده (Data Carrier) را دارند، از record استفاده می‌کنیم که Thread-Safe است و کدهای زائد را حذف می‌کند.
Java

package com.example.JavaFieldLevelAuthorization;

public record User(String username, String name, String email, String phone, Role role) {}

۳. فایل AuthService.java (امنیت مبتنی بر لیست سفید)
Java

package com.example.JavaFieldLevelAuthorization;

public class AuthService {
    
    // ⭐ ترفند سنیور: بررسی صریح هویت و سطح دسترسی با رویکرد Fail-Safe
    public boolean canViewSensitiveFields(User viewer, User target) {
        if (viewer == null || target == null) return false;
        
        // کاربر مجاز است اگر: دسترسی مدیریتی داشته باشد، یا بخواهد اطلاعات خودش را ببیند
        return viewer.role().hasElevatedPrivileges() || viewer.username().equals(target.username());
    }
}

۴. فایل UserService.java (لایه داده کاملاً تمیز)

این کلاس حالا فقط وظیفه جستجو و مدیریت لیست را دارد و از Optional و Stream API استفاده می‌کند.
Java

package com.example.JavaFieldLevelAuthorization;

import java.util.List;
import java.util.Optional;

public class UserService {
    // لیست غیرقابل تغییر (Immutable) برای جلوگیری از دستکاری تصادفی
    private final List<User> users = List.of(
            new User("admin", "Admin", "admin@example.com", "09120000001", Role.ADMIN),
            new User("manager", "Manager", "manager@example.com", "09120000002", Role.MANAGER),
            new User("user1", "User One", "user1@example.com", "09120000003", Role.USER),
            new User("user2", "User Two", "user2@example.com", "09120000004", Role.USER)
    );

    // ⭐ ترفند سنیور: بازگرداندن Optional به جای null
    public Optional<User> findByUsername(String username) {
        return users.stream()
                .filter(user -> user.username().equals(username))
                .findFirst();
    }

    public List<User> findAll() {
        return users;
    }
}

۵. فایل UserPresenter.java (کلاس جدید برای لایه نمایش)

منطق ماسک کردن و نمایش داده‌ها به یک کلاس اختصاصی منتقل شد تا اصل SRP کاملاً رعایت شود.
Java

package com.example.JavaFieldLevelAuthorization;

public class UserPresenter {
    
    private static final String MASKED_VALUE = "[RESTRICTED]";

    // ⭐ ترفند سنیور: ساختاردهی خروجی به گونه‌ای که ساختار ثابت بماند اما داده‌ها مخفی شوند
    public static String formatUser(User user, boolean showSensitiveData) {
        String email = showSensitiveData ? user.email() : MASKED_VALUE;
        String phone = showSensitiveData ? user.phone() : MASKED_VALUE;

        // استفاده از String.format برای خوانایی بسیار بالاتر
        return String.format("Username: %-10s | Name: %-10s | Role: %-7s | Email: %-20s | Phone: %s",
                user.username(), user.name(), user.role(), email, phone);
    }
}

۶. فایل Application.java (مدیریت جریان اصلی با منابع ایمن)
Java

package com.example.JavaFieldLevelAuthorization;

import java.util.Scanner;

public class Application {
    private final UserService userService = new UserService();
    private final AuthService authService = new AuthService();

    public void run() {
        // مدیریت ایمن منابع (جلوگیری از Memory Leak)
        try (Scanner scanner = new Scanner(System.in)) {
            System.out.print("Login with username: ");
            String username = scanner.nextLine().trim();

            // مدیریت ایمن مقادیر خالی با استفاده از Optional
            User currentUser = userService.findByUsername(username).orElse(null);
            
            if (currentUser == null) {
                System.out.println("❌ Authentication Failed: User not found.");
                return;
            }

            System.out.println("\n✅ Welcome, " + currentUser.name() + " (" + currentUser.role() + ")");
            System.out.println("Type 'list' to see all users or 'exit' to quit.");

            while (true) {
                System.out.print("> ");
                String cmd = scanner.nextLine().trim().toLowerCase();
                
                if (cmd.equals("exit")) {
                    System.out.println("Goodbye!");
                    break;
                }
                
                if (cmd.equals("list")) {
                    System.out.println("\n--- Users Directory ---");
                    for (User targetUser : userService.findAll()) {
                        boolean hasAccess = authService.canViewSensitiveFields(currentUser, targetUser);
                        System.out.println(UserPresenter.formatUser(targetUser, hasAccess));
                    }
                    System.out.println("-----------------------\n");
                } else {
                    System.out.println("Unknown command.");
                }
            }
        }
    }
}


-----
fileresourceprocessor
package com.example;

import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.util.List;
import java.util.stream.Collectors;
import java.util.stream.Stream;

public class FileResourceProcessor {

    // ⭐ ترفند سنیور: تعریف ثابت برای جلوگیری از تکرار Magic String
    private static final String DATA_PREFIX = "#DATA";

    public static void main(String[] args) {
        if (args.length < 2) {
            System.err.println("Usage: java FileResourceProcessor <input_directory> <output_file>");
            return;
        }

        String inputDir = args[0];
        Path outputPath = Paths.get(args[1]);

        try {
            List<String> result = processFiles(inputDir);
            
            // ⭐ ترفند سنیور ۱: استفاده از Files.write
            // این متد به صورت خودکار فایل را باز می‌کند، لیست را خط‌به‌خط می‌نویسد، انکودینگ را اعمال می‌کند 
            // و در نهایت فایل را ایمن می‌بندد (حذف نیاز به BufferedWriter دستی).
            Files.write(outputPath, result, StandardCharsets.UTF_8);
            
            System.out.println("✅ Processing complete. Output written to " + outputPath.toAbsolutePath());
        } catch (IOException e) {
            System.err.println("❌ Fatal Error during I/O operations: " + e.getMessage());
        }
    }

    public static List<String> processFiles(String directory) throws IOException {
        // مدیریت ایمن استریمِ دایرکتوری‌ها
        try (Stream<Path> paths = Files.walk(Paths.get(directory))) {
            return paths
                    .filter(Files::isRegularFile)
                    .filter(path -> path.toString().endsWith(".txt"))
                    // استخراج داده‌های هر فایل به صورت مجزا و سپس ترکیب آن‌ها
                    .flatMap(path -> extractDataLines(path).stream())
                    .collect(Collectors.toList());
        }
    }

    // ⭐ ترفند سنیور ۲: ایزوله کردن منطق استریم فایل برای جلوگیری از باگ Stream closed
    private static List<String> extractDataLines(Path filePath) {
        // استفاده از Files.lines همراه با انکودینگ صریح
        // با قرار دادن در بلوک try-with-resources، هندل فایل بلافاصله پس از پردازش بسته می‌شود (جلوگیری از Memory Leak)
        try (Stream<String> lines = Files.lines(filePath, StandardCharsets.UTF_8)) {
            return lines
                    .filter(line -> line.startsWith(DATA_PREFIX))
                    .map(line -> line.substring(DATA_PREFIX.length())) // استفاده از طول پیشوند به صورت داینامیک
                    .collect(Collectors.toList());
        } catch (IOException e) {
            // برنامه‌نویسی تدافعی: اگر یک فایل قفل بود، کل فرآیند از کار نمی‌افتد، فقط آن فایل رد می‌شود
            System.err.println("⚠️ Warning: Could not read file " + filePath + " -> " + e.getMessage());
            return List.of(); 
        }
    }
}


-----------



extensiblecommandprocessor



Java

package org.example;

public interface Command {
    // آرایه‌ای که به اینجا پاس داده می‌شود، فقط شامل آرگومان‌ها خواهد بود (بدون نام خود دستور)
    void execute(String[] args);
}

۲. فایل CommandProcessor.java (هسته کاملاً داینامیک و OCP-Compliant)
Java

package org.example;

import java.util.Arrays;
import java.util.HashMap;
import java.util.Map;

public class CommandProcessor {
    
    // ⭐ ترفند سنیور: استفاده از Map به عنوان Registry برای نگهداری دستورات
    private final Map<String, Command> commandRegistry = new HashMap<>();

    // متد ثبت‌نام برای تزریق وابستگی‌ها از بیرون
    public void registerCommand(String commandName, Command command) {
        if (commandName == null || command == null) {
            throw new IllegalArgumentException("Command name and implementation cannot be null");
        }
        commandRegistry.put(commandName.toLowerCase(), command);
    }

    public void process(String input) {
        if (input == null || input.trim().isEmpty()) {
            return; // برنامه‌نویسی تدافعی
        }

        // استفاده از Regex برای جداسازی صحیح فاصله‌های اضافی احتمالی
        String[] tokens = input.trim().split("\\s+");
        String commandName = tokens[0].toLowerCase();

        // واکشی دستور از Registry بدون نیاز به حتی یک خط if-else
        Command command = commandRegistry.get(commandName);

        if (command != null) {
            // ⭐ ترفند سنیور: جدا کردن نام دستور از آرگومان‌ها
            String[] args = Arrays.copyOfRange(tokens, 1, tokens.length);
            command.execute(args);
        } else {
            System.out.println("Unknown command: " + commandName);
        }
    }
}

۳. فایل PrintCommand.java (استفاده از کتابخانه‌های بومی جاوا)
Java

package org.example;

public class PrintCommand implements Command {
    @Override
    public void execute(String[] args) {
        // ⭐ ترفند سنیور: به جای حلقه for و StringBuilder، از متد مدرن String.join استفاده کنید
        System.out.println(String.join(" ", args));
    }
}

۴. فایل SumCommand.java (استفاده از Stream API)
Java

package org.example;

import java.util.Arrays;

public class SumCommand implements Command {
    @Override
    public void execute(String[] args) {
        try {
            // ⭐ ترفند سنیور: استفاده از جاوا استریم برای کدهای ریاضی (Functional Programming)
            int sum = Arrays.stream(args)
                    .mapToInt(Integer::parseInt)
                    .sum();
            System.out.println(sum);
        } catch (NumberFormatException e) {
            // جلوگیری از کرش کردن برنامه در صورت ورود حروف به جای عدد
            System.err.println("Error: Invalid number format provided for sum.");
        }
    }
}

۵. فایل Main.java (نقطه مونتاژ سیستم یا Composition Root)

اینجا جایی است که سیستم سرهم می‌شود. کلاس Main تنها کلاسی است که می‌داند چه دستوراتی در سیستم وجود دارند.
Java

package org.example;

public class Main {
    public static void main(String[] args) {
        CommandProcessor processor = new CommandProcessor();

        // ۱. مرحله پیکربندی (Bootstrapping): ثبت دستورات در سیستم
        processor.registerCommand("print", new PrintCommand());
        processor.registerCommand("sum", new SumCommand());
        
        // اگر فردا کلاس MultiplyCommand را ساختید، فقط کافیست یک خط اینجا اضافه کنید:
        // processor.registerCommand("multiply", new MultiplyCommand());

        // ۲. مرحله اجرا (Execution)
        processor.process("print Hello, World!");
        processor.process("sum 2 3 4");
        processor.process("unknown_test 1 2"); // تست هندلینگ خطای دستور نامشخص
    }
}







-------------------------

disasterrecoverymanager







package com.example.disaster;

import java.util.*;

public class DisasterRecoveryManager {
    
    // دیتابیس اصلی سیستم
    private final Map<String, String> dataStore = new HashMap<>();
    
    // ⭐ ترفند سنیور ۱: استفاده از Record برای تعریف ساختار Immutable (غیرقابل تغییر) و امن بکاپ
    public record Backup(boolean isFull, Map<String, String> data, long timestamp) {}
    private final List<Backup> backups = new ArrayList<>();
    
    private int backupIntervalMinutes = 60;
    private int hardwareSwitchOverTimeSeconds = 0;
    private boolean disasterOccurred = false;

    public void configureBackup(int intervalMinutes) {
        this.backupIntervalMinutes = intervalMinutes;
    }

    public void configureHardwareSwitchOver(int timeSeconds) {
        this.hardwareSwitchOverTimeSeconds = timeSeconds;
    }

    public void putData(String key, String value) {
        // ⭐ ترفند سنیور ۲: برنامه‌نویسی تدافعی (Fail-Fast)
        // اگر فاجعه رخ داده و سیستم ریکاوری نشده، اجازه نوشتن داده جدید نمی‌دهیم
        if (disasterOccurred) {
            throw new IllegalStateException("❌ Cannot write data: System is down due to a disaster.");
        }
        dataStore.put(key, value);
    }

    public String getData(String key) {
        return dataStore.get(key);
    }

    public void createBackup() {
        if (backups.isEmpty()) {
            // اولین بکاپ همیشه باید کامل (Full) باشد
            backups.add(new Backup(true, new HashMap<>(dataStore), System.currentTimeMillis()));
            System.out.println("✅ Full Backup created successfully.");
        } else {
            // بکاپ‌های بعدی افزایشی (Incremental) هستند
            createIncrementalBackup();
        }
    }

    // متد خصوصی برای کپسوله‌سازی منطق بکاپ افزایشی
    private void createIncrementalBackup() {
        // ۱. بازسازی آخرین وضعیت بکاپ گرفته شده در حافظه
        Map<String, String> lastKnownState = new HashMap<>();
        for (Backup backup : backups) {
            lastKnownState.putAll(backup.data());
        }

        // ۲. پیدا کردن تفاوت‌ها (Delta) بین وضعیت فعلی و آخرین وضعیت بکاپ
        Map<String, String> delta = new HashMap<>();
        for (Map.Entry<String, String> entry : dataStore.entrySet()) {
            String key = entry.getKey();
            String currentValue = entry.getValue();
            
            // ⭐ ترفند سنیور ۳: اگر کلید جدید است، یا مقدار آن تغییر کرده، آن را ذخیره کن (O(N) Complexity)
            if (!lastKnownState.containsKey(key) || !Objects.equals(lastKnownState.get(key), currentValue)) {
                delta.put(key, currentValue);
            }
        }

        // ۳. ذخیره بکاپ افزایشی (فقط در صورتی که واقعاً تغییری رخ داده باشد)
        if (!delta.isEmpty()) {
            backups.add(new Backup(false, delta, System.currentTimeMillis()));
            System.out.println("✅ Incremental Backup created. Captured " + delta.size() + " changes.");
        } else {
            System.out.println("ℹ️ No data changes detected. Incremental Backup skipped.");
        }
    }

    public void simulateDisaster() {
        System.out.println("\n🔥 DISASTER STRUCK! ALL DATA LOST! 🔥");
        disasterOccurred = true;
        dataStore.clear(); // شبیه‌سازی از بین رفتن داده‌ها
    }

    public void recover() {
        if (!disasterOccurred) return;

        System.out.println("\n🛠️ Starting Disaster Recovery Protocol...");
        dataStore.clear(); // اطمینان از پاک بودن سیستم قبل از بازگردانی
        
        // اعمال بکاپ‌ها به ترتیب (ابتدا Full، سپس Incremental ها)
        for (Backup backup : backups) {
            dataStore.putAll(backup.data());
            String type = backup.isFull() ? "FULL" : "INCREMENTAL";
            System.out.println("   -> Applied " + type + " backup (Records: " + backup.data().size() + ")");
        }
        
        disasterOccurred = false;
        System.out.println("✅ System Recovered Successfully.\n");
    }

    public int calculateRTO() {
        // Recovery Time Objective (RTO)
        return backupIntervalMinutes * 60 + hardwareSwitchOverTimeSeconds;
    }

    public boolean isDisasterOccurred() {
        return disasterOccurred;
    }
}

----------------
LocalizedGreeter

package com.example.i18n;

import java.text.MessageFormat;
import java.util.List;
import java.util.Locale;
import java.util.Objects;
import java.util.ResourceBundle;

/** All user-facing text lives in messages*.properties; adding a language means adding a file. */
public class Greeter {
    private static final String BUNDLE = "messages";
    private static final ResourceBundle.Control NO_DEFAULT_LOCALE_FALLBACK =
            ResourceBundle.Control.getNoFallbackControl(List.of("java.properties"));

    private final Locale locale;
    private final ResourceBundle messages;

    public Greeter(Locale locale) {
        this.locale = Objects.requireNonNull(locale, "locale");
        this.messages = ResourceBundle.getBundle(BUNDLE, locale, NO_DEFAULT_LOCALE_FALLBACK);
    }

    public String welcome(String name) {
        return format("welcome", name);
    }

    public String cartSummary(int items, long totalRial) {
        return format("cart.summary", items, totalRial);
    }

    private String format(String key, Object... args) {
        return new MessageFormat(messages.getString(key), locale).format(args);
    }
}
package com.example.i18n;

import java.util.Locale;

public class Main {
    public static void main(String[] args) {
        for (Locale locale : new Locale[] {Locale.ENGLISH, Locale.forLanguageTag("fa"), Locale.GERMAN}) {
            Greeter greeter = new Greeter(locale);
            System.out.println(greeter.welcome("Sara"));
            System.out.println(greeter.cartSummary(0, 0));
            System.out.println(greeter.cartSummary(1, 12_500));
            System.out.println(greeter.cartSummary(3, 1_250_000));
        }
    }
}
package com.example.i18n;

import static org.junit.jupiter.api.Assertions.*;

import java.util.Locale;
import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

class GreeterTest {

    private static final Locale FA = Locale.forLanguageTag("fa");
    private Locale originalDefault;

    @BeforeEach
    void rememberDefault() {
        originalDefault = Locale.getDefault();
    }

    @AfterEach
    void restoreDefault() {
        Locale.setDefault(originalDefault);
    }

    @Test
    void welcomesInEnglish() {
        assertEquals("Welcome, Sara!", new Greeter(Locale.ENGLISH).welcome("Sara"));
    }

    @Test
    void welcomesInPersian() {
        assertEquals("خوش آمدید، سارا!", new Greeter(FA).welcome("سارا"));
    }

    @Test
    void englishCartUsesPluralRulesAndGrouping() {
        Greeter greeter = new Greeter(Locale.ENGLISH);
        assertEquals("Your cart is empty", greeter.cartSummary(0, 0));
        assertEquals("Your cart: 1 item, total 12,500 IRR", greeter.cartSummary(1, 12_500));
        assertEquals("Your cart: 3 items, total 1,250,000 IRR", greeter.cartSummary(3, 1_250_000));
    }

    @Test
    void persianCartUsesPersianDigitsAndSeparator() {
        Greeter greeter = new Greeter(FA);
        assertEquals("سبد شما خالی است", greeter.cartSummary(0, 0));
        assertEquals("سبد شما: ۳ کالا، مجموع ۱۲٬۵۰۰ ریال", greeter.cartSummary(3, 12_500));
    }

    @Test
    void unsupportedLocaleFallsBackToEnglishEvenWhenJvmDefaultIsPersian() {
        Locale.setDefault(FA);
        assertEquals("Welcome, Hans!", new Greeter(Locale.GERMAN).welcome("Hans"));
    }

    @Test
    void rejectsNullLocale() {
        assertThrows(NullPointerException.class, () -> new Greeter(null));
    }
}
welcome=Welcome, {0}!
cart.summary={0,choice,0#Your cart is empty|1#Your cart: 1 item, total {1,number,integer} IRR|1<Your cart: {0,number,integer} items, total {1,number,integer} IRR}
welcome=خوش آمدید، {0}!
cart.summary={0,choice,0#سبد شما خالی است|0<سبد شما: {0,number,integer} کالا، مجموع {1,number,integer} ریال}
------------
TtlLruCache
package com.example.cache;

import java.time.Duration;
import java.util.LinkedHashMap;
import java.util.Map;
import java.util.Objects;
import java.util.Optional;
import java.util.concurrent.locks.ReentrantLock;
import java.util.function.LongSupplier;

/** Thread-safe LRU cache with time-to-live. get and put are O(1). */
public class LruCache<K, V> {

    private record Entry<V>(V value, long expiresAt) {
    }

    private final long ttlMillis;
    private final LongSupplier nowMillis;
    private final Map<K, Entry<V>> entries;
    private final ReentrantLock lock = new ReentrantLock();
    private long hits;
    private long misses;

    public LruCache(int capacity, Duration ttl, LongSupplier nowMillis) {
        if (capacity <= 0) {
            throw new IllegalArgumentException("capacity must be positive");
        }
        if (ttl == null || ttl.isZero() || ttl.isNegative()) {
            throw new IllegalArgumentException("ttl must be positive");
        }
        this.ttlMillis = ttl.toMillis();
        this.nowMillis = Objects.requireNonNull(nowMillis, "nowMillis");
        this.entries = new LinkedHashMap<>(16, 0.75f, true) {
            @Override
            protected boolean removeEldestEntry(Map.Entry<K, Entry<V>> eldest) {
                return size() > capacity;
            }
        };
    }

    public void put(K key, V value) {
        Objects.requireNonNull(key, "key");
        Objects.requireNonNull(value, "value");
        long expiresAt = nowMillis.getAsLong() + ttlMillis;
        lock.lock();
        try {
            entries.put(key, new Entry<>(value, expiresAt));
        } finally {
            lock.unlock();
        }
    }

    public Optional<V> get(K key) {
        long now = nowMillis.getAsLong();
        lock.lock();
        try {
            Entry<V> entry = entries.get(key);
            if (entry != null && now >= entry.expiresAt()) {
                entries.remove(key);
                entry = null;
            }
            if (entry == null) {
                misses++;
                return Optional.empty();
            }
            hits++;
            return Optional.of(entry.value());
        } finally {
            lock.unlock();
        }
    }

    public int size() {
        lock.lock();
        try {
            return entries.size();
        } finally {
            lock.unlock();
        }
    }

    public long hits() {
        lock.lock();
        try {
            return hits;
        } finally {
            lock.unlock();
        }
    }

    public long misses() {
        lock.lock();
        try {
            return misses;
        } finally {
            lock.unlock();
        }
    }
}
package com.example.cache;

import java.time.Duration;

public class Main {
    public static void main(String[] args) {
        LruCache<Integer, String> cache = new LruCache<>(50_000, Duration.ofMinutes(5), System::currentTimeMillis);
        long start = System.nanoTime();
        for (int i = 0; i < 100_000; i++) {
            cache.put(i, "value-" + i);
            cache.get(i / 2);
        }
        System.out.printf("size=%d hits=%d misses=%d time=%d ms%n",
                cache.size(), cache.hits(), cache.misses(), (System.nanoTime() - start) / 1_000_000);
    }
}
package com.example.cache;

import static org.junit.jupiter.api.Assertions.*;

import java.time.Duration;
import java.util.Optional;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;
import java.util.concurrent.ThreadLocalRandom;
import java.util.concurrent.TimeUnit;
import java.util.ArrayList;
import java.util.List;
import org.junit.jupiter.api.Test;

class LruCacheTest {

    private long now = 0;

    private LruCache<String, Integer> cache(int capacity) {
        return new LruCache<>(capacity, Duration.ofSeconds(1), () -> now);
    }

    @Test
    void evictsLeastRecentlyUsedEntry() {
        LruCache<String, Integer> cache = cache(2);
        cache.put("a", 1);
        cache.put("b", 2);
        cache.get("a");
        cache.put("c", 3);
        assertEquals(Optional.of(1), cache.get("a"));
        assertEquals(Optional.empty(), cache.get("b"), "b was the least recently used");
        assertEquals(Optional.of(3), cache.get("c"));
        assertEquals(2, cache.size());
    }

    @Test
    void updatingAKeyRefreshesValueAndRecency() {
        LruCache<String, Integer> cache = cache(2);
        cache.put("a", 1);
        cache.put("b", 2);
        cache.put("a", 10);
        cache.put("c", 3);
        assertEquals(Optional.of(10), cache.get("a"));
        assertEquals(Optional.empty(), cache.get("b"));
    }

    @Test
    void entriesExpireAfterTtl() {
        LruCache<String, Integer> cache = cache(10);
        cache.put("a", 1);
        now += 999;
        assertEquals(Optional.of(1), cache.get("a"));
        now += 1;
        assertEquals(Optional.empty(), cache.get("a"), "expired at exactly ttl");
        assertEquals(0, cache.size(), "expired entries are removed");
    }

    @Test
    void countsHitsAndMisses() {
        LruCache<String, Integer> cache = cache(10);
        cache.put("a", 1);
        cache.get("a");
        cache.get("a");
        cache.get("x");
        assertEquals(2, cache.hits());
        assertEquals(1, cache.misses());
    }

    @Test
    void rejectsInvalidArguments() {
        assertThrows(IllegalArgumentException.class, () -> new LruCache<String, Integer>(0, Duration.ofSeconds(1), () -> 0));
        assertThrows(IllegalArgumentException.class, () -> new LruCache<String, Integer>(1, Duration.ZERO, () -> 0));
        LruCache<String, Integer> cache = cache(1);
        assertThrows(NullPointerException.class, () -> cache.put(null, 1));
        assertThrows(NullPointerException.class, () -> cache.put("a", null));
    }

    @Test
    void operationsAreConstantTime() {
        LruCache<Integer, Integer> cache = new LruCache<>(100_000, Duration.ofMinutes(1), () -> 0);
        assertTimeoutPreemptively(Duration.ofSeconds(3), () -> {
            for (int i = 0; i < 300_000; i++) {
                cache.put(i, i);
                cache.get(i - 50_000);
            }
        });
        assertEquals(100_000, cache.size());
    }

    @Test
    void staysWithinCapacityUnderConcurrentLoad() throws Exception {
        LruCache<Integer, Integer> cache = new LruCache<>(1_000, Duration.ofMinutes(1), () -> 0);
        ExecutorService pool = Executors.newFixedThreadPool(8);
        List<Future<?>> futures = new ArrayList<>();
        for (int t = 0; t < 8; t++) {
            futures.add(pool.submit(() -> {
                for (int i = 0; i < 20_000; i++) {
                    int key = ThreadLocalRandom.current().nextInt(5_000);
                    cache.put(key, key);
                    cache.get(key);
                }
            }));
        }
        for (Future<?> f : futures) {
            f.get(10, TimeUnit.SECONDS);
        }
        pool.shutdown();
        assertTrue(cache.size() <= 1_000, "size was " + cache.size());
        assertEquals(160_000, cache.hits() + cache.misses(), "no lost updates in the statistics");
    }
}
---
ThreadSafeDataAggregator
package com.example.aggregator;

import java.util.HashMap;
import java.util.Map;
import java.util.Objects;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;
import java.util.concurrent.atomic.LongAdder;

/**
 * Thread-safe, high-throughput aggregator of {@code long} values grouped by a String key.
 *
 * <p>Design:
 * <ul>
 *   <li>{@link ConcurrentHashMap} keeps the key space safe without a global lock.</li>
 *   <li>Each key owns a {@link LongAdder}. Under heavy contention on the same key the
 *       adder spreads updates over several internal cells, so threads rarely collide.
 *       It also avoids allocating a new boxed {@code Long} on every update.</li>
 *   <li>{@code computeIfAbsent} creates the adder for a key exactly once, atomically.</li>
 * </ul>
 *
 * <p>All methods may be called concurrently from any number of threads.
 */
public class DataAggregator {

    private final ConcurrentMap<String, LongAdder> totals = new ConcurrentHashMap<>();

    /**
     * Adds {@code value} to the running total of {@code key}.
     *
     * @param key   aggregation key, must not be {@code null}
     * @param value amount to add, may be negative
     * @throws NullPointerException if {@code key} is {@code null}
     */
    public void aggregate(String key, long value) {
        Objects.requireNonNull(key, "key must not be null");
        totals.computeIfAbsent(key, k -> new LongAdder()).add(value);
    }

    /**
     * Returns the current total of {@code key}, or {@code 0} when the key was never seen.
     *
     * @param key aggregation key, must not be {@code null}
     * @return current total
     */
    public long get(String key) {
        Objects.requireNonNull(key, "key must not be null");
        LongAdder adder = totals.get(key);
        return adder == null ? 0L : adder.sum();
    }

    /**
     * Returns a snapshot of all totals. The returned map is a detached copy: changing it
     * does not change the aggregator. While writers are still running, the snapshot is
     * weakly consistent: keys are read one by one, and each {@link LongAdder#sum()} may miss
     * updates that happen while it is summing. Once all writers have finished, it is exact.
     *
     * @return snapshot of key to total
     */
    public Map<String, Long> getAll() {
        Map<String, Long> snapshot = new HashMap<>(totals.size() * 2);
        totals.forEach((key, adder) -> snapshot.put(key, adder.sum()));
        return snapshot;
    }
}
package com.example.aggregator;

import java.util.Map;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.ThreadLocalRandom;
import java.util.concurrent.TimeUnit;
import java.util.logging.Logger;

/**
 * Load harness: many threads update the aggregator at the same time, then the grand
 * total is checked against the expected value (no lost updates).
 */
public final class Main {

    private static final Logger LOG = Logger.getLogger(Main.class.getName());

    private static final int THREADS = 20;
    private static final int ITERATIONS = 100_000;
    private static final int KEY_COUNT = 10;

    private Main() {
    }

    public static void main(String[] args) throws InterruptedException {
        DataAggregator aggregator = new DataAggregator();
        ExecutorService pool = Executors.newFixedThreadPool(THREADS);
        long start = System.nanoTime();

        for (int t = 0; t < THREADS; t++) {
            pool.execute(() -> {
                // One random generator per thread: no contention on a shared seed.
                ThreadLocalRandom random = ThreadLocalRandom.current();
                for (int i = 0; i < ITERATIONS; i++) {
                    aggregator.aggregate("key" + random.nextInt(KEY_COUNT), 1);
                }
            });
        }

        pool.shutdown();
        if (!pool.awaitTermination(1, TimeUnit.MINUTES)) {
            pool.shutdownNow();
            throw new IllegalStateException("Workers did not finish in time");
        }
        long elapsedMs = TimeUnit.NANOSECONDS.toMillis(System.nanoTime() - start);

        Map<String, Long> result = aggregator.getAll();
        long total = result.values().stream().mapToLong(Long::longValue).sum();
        long expected = (long) THREADS * ITERATIONS;

        LOG.info(() -> "Totals: " + result);
        LOG.info(() -> "Grand total: " + total + " (expected " + expected + ")"
                + (total == expected ? " -> OK, no lost updates" : " -> LOST UPDATES"));
        LOG.info(() -> "Elapsed: " + elapsedMs + " ms");
    }
}
package com.example.aggregator;

import org.junit.jupiter.api.Test;

import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;
import java.util.concurrent.TimeUnit;

import static org.junit.jupiter.api.Assertions.assertDoesNotThrow;
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.junit.jupiter.api.Assertions.assertTrue;

class DataAggregatorTest {

    @Test
    void sumsValuesOfSameKey() {
        DataAggregator aggregator = new DataAggregator();
        aggregator.aggregate("a", 5);
        aggregator.aggregate("a", 7);
        aggregator.aggregate("b", 1);

        assertEquals(12L, aggregator.get("a"));
        assertEquals(1L, aggregator.get("b"));
        assertEquals(Map.of("a", 12L, "b", 1L), aggregator.getAll());
    }

    @Test
    void supportsNegativeValues() {
        DataAggregator aggregator = new DataAggregator();
        aggregator.aggregate("a", 10);
        aggregator.aggregate("a", -4);

        assertEquals(6L, aggregator.get("a"));
    }

    @Test
    void unknownKeyIsZeroAndEmptyAggregatorHasNoKeys() {
        DataAggregator aggregator = new DataAggregator();

        assertEquals(0L, aggregator.get("missing"));
        assertTrue(aggregator.getAll().isEmpty());
    }

    @Test
    void nullKeyIsRejected() {
        DataAggregator aggregator = new DataAggregator();

        assertThrows(NullPointerException.class, () -> aggregator.aggregate(null, 1));
        assertThrows(NullPointerException.class, () -> aggregator.get(null));
    }

    @Test
    void getAllReturnsDetachedSnapshot() {
        DataAggregator aggregator = new DataAggregator();
        aggregator.aggregate("a", 1);

        Map<String, Long> snapshot = aggregator.getAll();
        snapshot.put("a", 999L);
        snapshot.put("x", 5L);

        assertEquals(1L, aggregator.get("a"));
        assertEquals(0L, aggregator.get("x"));
    }

    @Test
    void concurrentUpdatesLoseNothing() throws Exception {
        DataAggregator aggregator = new DataAggregator();
        int threads = 32;
        int perThread = 50_000;
        int keys = 4; // few keys = hot keys = maximum contention

        ExecutorService pool = Executors.newFixedThreadPool(threads);
        CountDownLatch ready = new CountDownLatch(threads);
        CountDownLatch go = new CountDownLatch(1);
        List<Future<?>> futures = new ArrayList<>();
        try {
            for (int t = 0; t < threads; t++) {
                futures.add(pool.submit(() -> {
                    ready.countDown();
                    go.await(); // start all threads at the same moment
                    for (int i = 0; i < perThread; i++) {
                        aggregator.aggregate("key" + (i % keys), 1);
                    }
                    return null;
                }));
            }
            assertTrue(ready.await(10, TimeUnit.SECONDS), "threads did not start");
            go.countDown();
            for (Future<?> future : futures) {
                future.get(60, TimeUnit.SECONDS); // rethrows any worker failure
            }
        } finally {
            pool.shutdownNow();
        }

        long expectedPerKey = (long) threads * perThread / keys;
        for (int k = 0; k < keys; k++) {
            assertEquals(expectedPerKey, aggregator.get("key" + k), "lost update on key" + k);
        }
        long total = aggregator.getAll().values().stream().mapToLong(Long::longValue).sum();
        assertEquals((long) threads * perThread, total);
    }

    @Test
    void concurrentFirstUseOfNewKeysLosesNothing() throws Exception {
        DataAggregator aggregator = new DataAggregator();
        int threads = 16;
        int keys = 20_000; // every key is created while all threads race for it

        ExecutorService pool = Executors.newFixedThreadPool(threads);
        CountDownLatch ready = new CountDownLatch(threads);
        CountDownLatch go = new CountDownLatch(1);
        List<Future<?>> futures = new ArrayList<>();
        try {
            for (int t = 0; t < threads; t++) {
                futures.add(pool.submit(() -> {
                    ready.countDown();
                    go.await();
                    for (int k = 0; k < keys; k++) {
                        aggregator.aggregate("new" + k, 1);
                    }
                    return null;
                }));
            }
            assertTrue(ready.await(10, TimeUnit.SECONDS), "threads did not start");
            go.countDown();
            for (Future<?> future : futures) {
                future.get(60, TimeUnit.SECONDS);
            }
        } finally {
            pool.shutdownNow();
        }

        Map<String, Long> all = aggregator.getAll();
        assertEquals(keys, all.size());
        for (int k = 0; k < keys; k++) {
            assertEquals(threads, all.get("new" + k), "lost update on new" + k);
        }
    }

    @Test
    void readersCanRunWhileWritersAreActive() throws Exception {
        DataAggregator aggregator = new DataAggregator();
        int writers = 8;
        int perWriter = 20_000;

        ExecutorService pool = Executors.newFixedThreadPool(writers + 1);
        try {
            List<Future<?>> futures = new ArrayList<>();
            for (int w = 0; w < writers; w++) {
                futures.add(pool.submit(() -> {
                    for (int i = 0; i < perWriter; i++) {
                        aggregator.aggregate("k", 1);
                    }
                }));
            }
            // A reader takes snapshots in parallel: values must never go backwards.
            Future<?> reader = pool.submit(() -> {
                long previous = 0;
                for (int i = 0; i < 1_000; i++) {
                    long current = aggregator.getAll().getOrDefault("k", 0L);
                    assertTrue(current >= previous, "total went backwards");
                    previous = current;
                }
            });
            for (Future<?> future : futures) {
                future.get(60, TimeUnit.SECONDS);
            }
            reader.get(60, TimeUnit.SECONDS);
        } finally {
            pool.shutdownNow();
        }

        assertEquals((long) writers * perWriter, aggregator.get("k"));
    }

    @Test
    void mainRunsWithoutError() {
        assertDoesNotThrow(() -> Main.main(new String[0]));
    }
}
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>ThreadSafeDataAggregator</artifactId>
    <version>1.0-SNAPSHOT</version>
    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <junit.version>5.10.2</junit.version>
        <!-- SonarQube reads coverage from this JaCoCo XML report -->
        <sonar.coverage.jacoco.xmlReportPaths>${project.build.directory}/site/jacoco/jacoco.xml</sonar.coverage.jacoco.xmlReportPaths>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>${junit.version}</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.2.5</version>
            </plugin>
            <plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>exec-maven-plugin</artifactId>
                <version>3.1.1</version>
                <configuration>
                    <mainClass>com.example.aggregator.Main</mainClass>
                </configuration>
            </plugin>
            <plugin>
                <groupId>org.jacoco</groupId>
                <artifactId>jacoco-maven-plugin</artifactId>
                <version>0.8.14</version>
                <executions>
                    <execution>
                        <id>prepare-agent</id>
                        <goals>
                            <goal>prepare-agent</goal>
                        </goals>
                    </execution>
                    <execution>
                        <id>report</id>
                        <phase>verify</phase>
                        <goals>
                            <goal>report</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
-----------
ratelimiter
package com.example.ratelimit;

import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        RateLimiter limiter = new RateLimiter(1_000, 0, TimeSource.system());
        AtomicInteger allowed = new AtomicInteger();
        try (ExecutorService pool = Executors.newFixedThreadPool(8)) {
            for (int i = 0; i < 4_000; i++) {
                pool.submit(() -> {
                    if (limiter.tryAcquire("client-1")) {
                        allowed.incrementAndGet();
                    }
                });
            }
            pool.shutdown();
            pool.awaitTermination(10, TimeUnit.SECONDS);
        }
        System.out.println("Allowed (expected 1000): " + allowed.get());
    }
}
package com.example.ratelimit;

import java.util.Map;
import java.util.Objects;
import java.util.concurrent.ConcurrentHashMap;

/**
 * Thread-safe per-client token bucket. Each client gets its own bucket and its own lock,
 * so different clients never contend with each other.
 */
public class RateLimiter {
    private static final double NANOS_PER_SECOND = 1_000_000_000.0;

    private final int capacity;
    private final double refillPerSecond;
    private final TimeSource time;
    private final Map<String, Bucket> buckets = new ConcurrentHashMap<>();

    public RateLimiter(int capacity, double refillPerSecond, TimeSource time) {
        if (capacity <= 0) {
            throw new IllegalArgumentException("capacity must be positive");
        }
        if (!Double.isFinite(refillPerSecond) || refillPerSecond < 0) { // rejects NaN and infinity too
            throw new IllegalArgumentException("refillPerSecond must be a finite, non-negative number");
        }
        this.capacity = capacity;
        this.refillPerSecond = refillPerSecond;
        this.time = Objects.requireNonNull(time, "time");
    }

    public boolean tryAcquire(String clientId) {
        Objects.requireNonNull(clientId, "clientId");
        Bucket bucket = buckets.computeIfAbsent(clientId, id -> new Bucket(capacity, time.nanos()));
        return bucket.tryTake(time.nanos());
    }

    private final class Bucket {
        private double tokens;
        private long lastRefillNanos;

        Bucket(double tokens, long now) {
            this.tokens = tokens;
            this.lastRefillNanos = now;
        }

        synchronized boolean tryTake(long now) {
            long elapsed = now - lastRefillNanos;
            if (elapsed > 0) {
                tokens = Math.min(capacity, tokens + elapsed * refillPerSecond / NANOS_PER_SECOND);
                lastRefillNanos = now;
            }
            if (tokens >= 1) {
                tokens -= 1;
                return true;
            }
            return false;
        }
    }
}
package com.example.ratelimit;

/** Abstraction over the system clock so tests can control time. */
@FunctionalInterface
public interface TimeSource {
    long nanos();

    static TimeSource system() {
        return System::nanoTime;
    }
}
----------
DiscountEngine 
package com.example.discount;

import java.util.List;
import java.util.Objects;
import java.util.ServiceLoader;

/** Applies pricing rules in order. Closed for modification, open for new rules. */
public class DiscountEngine {
    private final List<DiscountRule> rules;

    public DiscountEngine(List<DiscountRule> rules) {
        this.rules = List.copyOf(rules);
    }

    public static DiscountEngine withDefaultRules() {
        return new DiscountEngine(List.of(
                new PercentageForCustomerTypeRule("VIP", 90),
                new PercentageForCustomerTypeRule("EMPLOYEE", 70),
                new FixedAmountCouponRule("NOWRUZ", 50_000)));
    }

    public static DiscountEngine fromServiceLoader() {
        List<DiscountRule> discovered = ServiceLoader.load(DiscountRule.class).stream()
                .map(ServiceLoader.Provider::get)
                .toList();
        return new DiscountEngine(discovered);
    }

    public long finalPrice(Order order) {
        Objects.requireNonNull(order, "order");
        long price = order.subtotal();
        for (DiscountRule rule : rules) {
            if (rule.appliesTo(order)) {
                price = Math.max(0, rule.apply(order, price));
            }
        }
        return price;
    }
}
package com.example.discount;

/** One pricing rule. Implementations must be stateless so the engine can share them. */
public interface DiscountRule {
    boolean appliesTo(Order order);

    long apply(Order order, long currentPrice);
}
package com.example.discount;

public class FixedAmountCouponRule implements DiscountRule {
    private final String couponCode;
    private final long amount;

    public FixedAmountCouponRule(String couponCode, long amount) {
        this.couponCode = couponCode;
        this.amount = amount;
    }

    @Override
    public boolean appliesTo(Order order) {
        return couponCode.equals(order.couponCode());
    }

    @Override
    public long apply(Order order, long currentPrice) {
        return currentPrice - amount;
    }
}
package com.example.discount;

public class Main {
    public static void main(String[] args) {
        DiscountEngine engine = DiscountEngine.withDefaultRules();
        System.out.println(engine.finalPrice(new Order(200_000, "VIP", null, 1)));
        System.out.println(engine.finalPrice(new Order(100_000, "EMPLOYEE", "NOWRUZ", 2)));
        System.out.println(engine.finalPrice(new Order(30_000, "REGULAR", "NOWRUZ", 1)));
    }
}
package com.example.discount;

/** Prices are in Rial. couponCode may be null. */
public record Order(long subtotal, String customerType, String couponCode, int itemCount) {
}
package com.example.discount;

public class PercentageForCustomerTypeRule implements DiscountRule {
    private final String customerType;
    private final int percentToPay;

    public PercentageForCustomerTypeRule(String customerType, int percentToPay) {
        this.customerType = customerType;
        this.percentToPay = percentToPay;
    }

    @Override
    public boolean appliesTo(Order order) {
        return customerType.equals(order.customerType());
    }

    @Override
    public long apply(Order order, long currentPrice) {
        return currentPrice * percentToPay / 100;
    }
}
----------
PiiMasking
package com.example.privacy;

enum AccessLevel { FULL, MASKED, NONE }
package com.example.privacy;

public record CustomerProfile(String username, String fullName, String email, String phone,
                              String nationalId, String passwordHash) {

    /** Records print every component by default; keep secrets out of logs. */
    @Override
    public String toString() {
        return "CustomerProfile[username=" + username + ", email=" + Masking.email(email) + "]";
    }
}
package com.example.privacy;

public class Main {
    public static void main(String[] args) {
        CustomerProfile sara = new CustomerProfile("sara", "Sara Ahmadi", "sara.ahmadi@example.com",
                "09121234567", "0012345678", "$2a$10$abcdefghijklmnopqrstuv");
        ProfileService service = new ProfileService();
        for (Viewer viewer : new Viewer[] {
                new Viewer("root", Role.ADMIN), new Viewer("help", Role.SUPPORT),
                new Viewer("sara", Role.USER), new Viewer("reza", Role.USER)}) {
            System.out.println(viewer.username() + " sees " + service.view(sara, viewer));
        }
        System.out.println(service.auditLoginEntry(sara));
    }
}
package com.example.privacy;

public final class Masking {
    private static final String FULLY_MASKED = "***";

    private Masking() {
    }

    public static String email(String email) {
        if (email == null) {
            return FULLY_MASKED;
        }
        int at = email.indexOf('@');
        if (at < 1 || at == email.length() - 1) {
            return FULLY_MASKED;
        }
        return email.charAt(0) + FULLY_MASKED + email.substring(at);
    }

    public static String phone(String phone) {
        if (phone == null || phone.length() < 8) {
            return FULLY_MASKED;
        }
        return phone.substring(0, 4) + FULLY_MASKED + phone.substring(phone.length() - 4);
    }

    public static String nationalId(String nationalId) {
        if (nationalId == null || nationalId.length() < 4) {
            return FULLY_MASKED;
        }
        int hidden = nationalId.length() - 4;
        return "*".repeat(hidden) + nationalId.substring(hidden);
    }
}
package com.example.privacy;

public class ProfileService {
    private static final String HIDDEN = "hidden";

    public ProfileView view(CustomerProfile profile, Viewer viewer) {
        return switch (accessLevel(profile, viewer)) {
            case FULL -> new ProfileView(profile.fullName(), profile.email(), profile.phone(), profile.nationalId());
            case MASKED -> new ProfileView(profile.fullName(), Masking.email(profile.email()),
                    Masking.phone(profile.phone()), Masking.nationalId(profile.nationalId()));
            case NONE -> new ProfileView(profile.fullName(), HIDDEN, HIDDEN, HIDDEN);
        };
    }

    public String auditLoginEntry(CustomerProfile profile) {
        return "LOGIN user=" + profile.username();
    }

    /** Single place that decides who sees what; anything unknown gets the least access. */
    private static AccessLevel accessLevel(CustomerProfile profile, Viewer viewer) {
        if (viewer == null || viewer.role() == null) {
            throw new SecurityException("authentication required");
        }
        if (viewer.role() == Role.ADMIN || viewer.username().equals(profile.username())) {
            return AccessLevel.FULL;
        }
        if (viewer.role() == Role.SUPPORT) {
            return AccessLevel.MASKED;
        }
        return AccessLevel.NONE;
    }
}
----------
SalesReportResources 
package com.example.report;

import java.io.BufferedReader;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.DirectoryStream;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.Map;
import java.util.TreeMap;

/**
 * Reads every CSV file (header: city,amount) in a directory and sums the amounts.
 * Files are streamed line by line and always closed; malformed lines are counted, not fatal.
 */
public class SalesReport {
    private static final char BOM = '﻿';
    private static final String HEADER = "city,amount";

    public Summary summarize(Path directory) throws IOException {
        if (directory == null || !Files.isDirectory(directory)) {
            throw new IllegalArgumentException("not a directory: " + directory);
        }
        Accumulator acc = new Accumulator();
        try (DirectoryStream<Path> files = Files.newDirectoryStream(directory, "*.csv")) {
            for (Path file : files) {
                if (Files.isRegularFile(file)) {
                    readFile(file, acc);
                }
            }
        }
        return new Summary(acc.total, acc.valid, acc.invalid, Map.copyOf(acc.perCity));
    }

    private static void readFile(Path file, Accumulator acc) throws IOException {
        try (BufferedReader reader = Files.newBufferedReader(file, StandardCharsets.UTF_8)) {
            String line;
            boolean first = true;
            while ((line = reader.readLine()) != null) {
                if (first) {
                    first = false;
                    line = stripBom(line);
                    if (line.trim().equalsIgnoreCase(HEADER)) {
                        continue;
                    }
                }
                if (!line.isBlank()) {
                    acc.accept(line);
                }
            }
        }
    }

    private static String stripBom(String line) {
        return !line.isEmpty() && line.charAt(0) == BOM ? line.substring(1) : line;
    }

    private static final class Accumulator {
        private long total;
        private int valid;
        private int invalid;
        private final Map<String, Long> perCity = new TreeMap<>();

        void accept(String line) {
            String[] parts = line.split(",", -1);
            if (parts.length != 2 || parts[0].isBlank()) {
                invalid++;
                return;
            }
            try {
                long amount = Long.parseLong(parts[1].trim());
                String city = parts[0].trim();
                total += amount;
                valid++;
                perCity.merge(city, amount, Long::sum);
            } catch (NumberFormatException e) {
                invalid++;
            }
        }
    }
}
package com.example.report;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class Main {
    public static void main(String[] args) throws IOException {
        Path dir = args.length > 0 ? Path.of(args[0]) : Files.createTempDirectory("sales");
        if (args.length == 0) {
            Files.writeString(dir.resolve("tehran.csv"), "city,amount\nتهران,1200\nتهران,800\n");
            Files.writeString(dir.resolve("mashhad.csv"), "city,amount\nمشهد,500\nمشهد,abc\n");
        }
        System.out.println(new SalesReport().summarize(dir));
    }
}
--------------
ScalableRequestCounter
package com.example;

import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.LongAdder;
import java.util.logging.Level;
import java.util.logging.Logger;

/**
 * Thread-safe request counter that stays fast under heavy contention.
 * <p>
 * {@link LongAdder} spreads concurrent updates over several internal cells,
 * so many threads can increment at the same time without fighting over one
 * memory location (unlike a lock or a single {@code AtomicLong}).
 */
public class ScalableRequestCounter {

    private static final Logger LOGGER = Logger.getLogger(ScalableRequestCounter.class.getName());

    static final int NUMBER_OF_TASKS = 1_000;
    static final int INCREMENTS_PER_TASK = 1_000;
    static final long TIMEOUT_SECONDS = 60;

    private final LongAdder counter = new LongAdder();

    /** Records one request. Safe to call from any number of threads. */
    public void increment() {
        counter.increment();
    }

    /**
     * Returns the current total. While other threads are still incrementing,
     * the value is a moment-in-time estimate; once they have finished it is exact.
     */
    public long getCounter() {
        return counter.sum();
    }

    /**
     * Simulates a burst of requests: {@code tasks} jobs, each calling
     * {@link #increment()} {@code incrementsPerTask} times, on a fixed pool.
     *
     * @return the counter value after every task has finished
     * @throws IllegalStateException if the tasks do not finish within {@code timeoutSeconds}
     * @throws InterruptedException  if the calling thread is interrupted while waiting
     */
    public static long simulateLoad(ScalableRequestCounter requestCounter, int tasks, int incrementsPerTask,
                                    int poolSize, long timeoutSeconds) throws InterruptedException {
        if (requestCounter == null) {
            throw new IllegalArgumentException("requestCounter must not be null");
        }
        if (tasks < 0 || incrementsPerTask < 0 || poolSize <= 0 || timeoutSeconds <= 0) {
            throw new IllegalArgumentException("tasks and incrementsPerTask must be >= 0; poolSize and timeoutSeconds must be > 0");
        }
        try (ExecutorService executor = Executors.newFixedThreadPool(poolSize)) {
            for (int i = 0; i < tasks; i++) {
                executor.execute(() -> incrementMany(requestCounter, incrementsPerTask));
            }
            executor.shutdown();
            if (!executor.awaitTermination(timeoutSeconds, TimeUnit.SECONDS)) {
                executor.shutdownNow();
                throw new IllegalStateException("Load simulation did not finish in " + timeoutSeconds + " s");
            }
        }
        return requestCounter.getCounter();
    }

    private static void incrementMany(ScalableRequestCounter requestCounter, int times) {
        for (int j = 0; j < times; j++) {
            requestCounter.increment();
        }
    }

    public static void main(String[] args) {
        int poolSize = Runtime.getRuntime().availableProcessors();
        try {
            long total = simulateLoad(new ScalableRequestCounter(), NUMBER_OF_TASKS, INCREMENTS_PER_TASK,
                    poolSize, TIMEOUT_SECONDS);
            LOGGER.info(() -> "Final counter value: " + total);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            LOGGER.log(Level.SEVERE, "Interrupted while waiting for the workers", e);
        }
    }
}package com.example;

import static org.junit.jupiter.api.Assertions.assertDoesNotThrow;
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.CountDownLatch;
import org.junit.jupiter.api.Test;

class ScalableRequestCounterTest {

    @Test
    void newCounterStartsAtZero() {
        assertEquals(0L, new ScalableRequestCounter().getCounter());
    }

    @Test
    void singleThreadIncrementsAreCounted() {
        ScalableRequestCounter counter = new ScalableRequestCounter();
        for (int i = 0; i < 5; i++) {
            counter.increment();
        }
        assertEquals(5L, counter.getCounter());
    }

    @Test
    void concurrentIncrementsAreNeverLost() throws InterruptedException {
        ScalableRequestCounter counter = new ScalableRequestCounter();
        int threads = 16;
        int incrementsPerThread = 100_000;
        CountDownLatch startGate = new CountDownLatch(1);
        CountDownLatch done = new CountDownLatch(threads);
        List<Thread> workers = new ArrayList<>();

        for (int t = 0; t < threads; t++) {
            Thread worker = new Thread(() -> {
                try {
                    startGate.await(); // all threads start together -> maximum contention
                    for (int i = 0; i < incrementsPerThread; i++) {
                        counter.increment();
                    }
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                } finally {
                    done.countDown();
                }
            });
            workers.add(worker);
            worker.start();
        }

        startGate.countDown();
        done.await();
        for (Thread worker : workers) {
            worker.join();
        }

        assertEquals((long) threads * incrementsPerThread, counter.getCounter());
    }

    @Test
    void simulateLoadReturnsExactTotal() throws InterruptedException {
        ScalableRequestCounter counter = new ScalableRequestCounter();
        long total = ScalableRequestCounter.simulateLoad(counter, 500, 2_000, 8, 30);
        assertEquals(1_000_000L, total);
        assertEquals(total, counter.getCounter());
    }

    @Test
    void simulateLoadWithNoTasksLeavesCounterAtZero() throws InterruptedException {
        assertEquals(0L, ScalableRequestCounter.simulateLoad(new ScalableRequestCounter(), 0, 10, 2, 5));
    }

    @Test
    void simulateLoadRejectsInvalidArguments() {
        ScalableRequestCounter counter = new ScalableRequestCounter();
        assertThrows(IllegalArgumentException.class, () -> ScalableRequestCounter.simulateLoad(null, 1, 1, 1, 1));
        assertThrows(IllegalArgumentException.class, () -> ScalableRequestCounter.simulateLoad(counter, -1, 1, 1, 1));
        assertThrows(IllegalArgumentException.class, () -> ScalableRequestCounter.simulateLoad(counter, 1, -1, 1, 1));
        assertThrows(IllegalArgumentException.class, () -> ScalableRequestCounter.simulateLoad(counter, 1, 1, 0, 1));
        assertThrows(IllegalArgumentException.class, () -> ScalableRequestCounter.simulateLoad(counter, 1, 1, 1, 0));
    }

    @Test
    void simulateLoadFailsFastOnTimeout() {
        // A counter whose increment blocks until the worker is interrupted (by shutdownNow).
        ScalableRequestCounter stuckCounter = new ScalableRequestCounter() {
            @Override
            public void increment() {
                try {
                    new CountDownLatch(1).await();
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            }
        };
        assertThrows(IllegalStateException.class,
                () -> ScalableRequestCounter.simulateLoad(stuckCounter, 1, 1, 1, 1));
    }

    @Test
    void mainRunsTheDemoWithoutErrors() {
        assertDoesNotThrow(() -> ScalableRequestCounter.main(new String[0]));
    }
}
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>ScalableRequestCounter</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <maven.compiler.release>21</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <junit.version>5.10.2</junit.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>${junit.version}</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.2.5</version>
            </plugin>
            <!-- Produces target/site/jacoco/jacoco.xml so SonarQube can show coverage -->
            <plugin>
                <groupId>org.jacoco</groupId>
                <artifactId>jacoco-maven-plugin</artifactId>
                <version>0.8.13</version>
                <executions>
                    <execution>
                        <id>prepare-agent</id>
                        <goals>
                            <goal>prepare-agent</goal>
                        </goals>
                    </execution>
                    <execution>
                        <id>report</id>
                        <phase>verify</phase>
                        <goals>
                            <goal>report</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
------



