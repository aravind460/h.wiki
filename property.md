package com.citi.db.sqoopimp;

import java.io.File;
import java.io.FileInputStream;
import java.io.IOException;
import java.util.Properties;

public class PropertyFile {
    static Properties prop = new Properties();

    public static Properties getProperty() throws IOException {

        FileInputStream input = null;
        String path = PropertyFile.class.getProtectionDomain().getCodeSource().getLocation().toString().substring(5);
        String pathname = path.substring(0, path.lastIndexOf(File.separator));
        System.out.println(pathname + path);
        String pfile = "/home/gff0276n/SQOOPIMP_HOME/config.properties";
        input = new FileInputStream(pfile);
        prop.load(input);
        return prop;
    }
}