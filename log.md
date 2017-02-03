package com.citi.db.sqoopimp;

import java.io.File;
import java.io.FileNotFoundException;
import java.io.IOException;
import java.util.Properties;
import java.util.Scanner;
import java.util.concurrent.Callable;
public class LogFileReader implements Callable<JobProgress> {
    static Properties prop = new Properties();
    JobProgress jobprogress = new JobProgress();
    //  String jobprogress;
    YarnClientThread yarnth = new YarnClientThread();
    @SuppressWarnings("resource")
	@Override
	public JobProgress call() throws Exception {

        System.out.println("Reading LogFile for ApplicationID");
        try {
            prop = PropertyFile.getProperty();
            Thread.sleep(30000);
            //Reading LogFile for ApplicationID
            File file = new File(prop.getProperty("LOGFILE"));
            Scanner input;
            input = new Scanner(file);
            boolean keepReading = true;
            String line;
            try {
                while (keepReading) {
                    line = input.nextLine();
                    if (line.contains("application application_")) {
                        String[] applicationLine = line.split(" ");
                        if (applicationLine.length > 5) {
                        	jobprogress =	yarnth.yarnlog(applicationLine[6].toString());
                        	keepReading = false;
                        	System.out.println("helloo");
                        }
                       }
                }
            } catch (Exception e) {
                System.exit(0);
            }

        } catch (FileNotFoundException e1) {

            e1.printStackTrace();
        } catch (InterruptedException e1) {

            e1.printStackTrace();
        } catch (IOException e1) {

            e1.printStackTrace();
        }
        System.out.println("print log"+" "+jobprogress);
       return jobprogress;
	}
 }