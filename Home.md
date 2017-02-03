package com.citi.db.sqoopimport;

import java.util.concurrent.Callable;
import java.util.concurrent.ExecutionException;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

public class AppMain {
    public static void main(String[] args) throws InterruptedException, ExecutionException {
        ExecutorService executor = Executors.newFixedThreadPool(5);
        Callable < String > callable = new ShellThread();
        Callable < String > callable1 = new LogFileReader();
        Future < String > future = executor.submit(callable);
        Future < String > future1 = executor.submit(callable1);
        String jobprogress = future1.get();
        if (future.isDone()) {
            System.out.println("Status of Thread one is Done");
            System.out.println("Status of Thread one is :" + " " + future.get());
        }
        if (future1.isDone()) {
            System.out.println("Status of Thread Two is :" + " " + jobprogress);
            //System.out.println("Future1 output="+future1.get());
            executor.shutdown();
        }
    }
}
