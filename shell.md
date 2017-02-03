package com.citi.db.sqoopimp;

import java.io.IOException;
import java.util.Properties;
import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.util.concurrent.Callable;

public class ShellThread1 implements Callable<String> {
	 static Properties prop = new Properties();
	@Override
	public String call() throws Exception {
	//	String shell = null;
		readBashScript();
		return "SUCCEEDED";
	}
 public static void readBashScript() {
        try {
        	
   System.out.println("in shell");
        	prop = PropertyFile.getProperty();
        	// calling .sh Script and passing parameters to it.
            Process proc = Runtime.getRuntime().exec(prop.getProperty("SCRIPT") +
                " " + prop.getProperty("TDUSER") +
                " " + prop.getProperty("TDDB") +
                " " + prop.getProperty("LOGFILE") +
                " " + prop.getProperty("TDTABLE") +
                " " + prop.getProperty("HIVEDB") +
                " " + prop.getProperty("HIVETABLE") +
                " " + prop.getProperty("MAPPERS") +
                " " + prop.getProperty("FILEFORMART") +
                " " + prop.getProperty("SPLITBYCOLUMN") +
                " " + prop.getProperty("SPLITBYAMP") +
                " " + prop.getProperty("JOBNAME") +
                " " + prop.getProperty("TDPASS") +
                " " + prop.getProperty("CLASS_PATH") +
                " " + prop.getProperty("TDHOST")+
                " " + prop.getProperty("RM_LOG") +
                " " + prop.getProperty("MAIN_SCRIPT"));
          
            BufferedReader read = new BufferedReader(new InputStreamReader(proc.getInputStream()));
            try {
                proc.waitFor();
            } catch (InterruptedException e) {
                System.out.println(e.getMessage());
            }
            while (read.ready()) {
                System.out.println(read.readLine());
            }
        } catch (IOException e) {

        }
    }
}