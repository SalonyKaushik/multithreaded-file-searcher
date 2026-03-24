# multithreaded-file-searcher
Multi-Threaded File Searcher is a Javabased used to search files in a directory and its subdirectoriesIt uses multithreading to perform parallel searching, making the process faster and more efficient.The program takes a file name or keyword as input and displays matching file paths.It demonstrates concepts like thread pools, file handling in Java.

import java.io.File;
import java.util.Scanner;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    private static final int MAX_THREADS = 5;
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.print("Enter directory path: ");
        String path = scanner.nextLine();
        System.out.print("Enter file name or keyword: ");
        String searchTerm = scanner.nextLine();
        File root = new File(path);
        if (!root.exists() || !root.isDirectory()) {
            System.out.println("Invalid directory!");
            return;
        }
        // Create thread pool
        ExecutorService executor = Executors.newFixedThreadPool(MAX_THREADS);
        // Start searching
        executor.execute(new SearchTask(root, searchTerm, executor));
        executor.shutdown(); // no new tasks
        System.out.println("Searching started...");
    }
}
// Runnable Task
class SearchTask implements Runnable {
    private File directory;
    private String searchTerm;
    private ExecutorService executor;
    public SearchTask(File directory, String searchTerm, ExecutorService executor) {
        this.directory = directory;
        this.searchTerm = searchTerm;
        this.executor = executor;
    }
    @Override
    public void run() {
        search(directory);
    }
    private void search(File dir) {
        File[] files = dir.listFiles();
        if (files == null) return;
        for (File file : files) {
            if (file.isDirectory()) {
                // Submit new task for sub-directory
                executor.execute(new SearchTask(file, searchTerm, executor));
            } else {
                if (file.getName().toLowerCase().contains(searchTerm.toLowerCase())) {
                    System.out.println("Found: " + file.getAbsolutePath());
                }
            }
        }
    }
}
