package com.citi.db.sqoopimp;

import java.io.IOException;

import org.apache.hadoop.mapred.JobID;
import org.apache.hadoop.mapreduce.Job;
import org.apache.hadoop.mapred.JobConf;
import org.apache.hadoop.mapred.JobClient;
import org.apache.hadoop.mapreduce.Cluster;
import org.apache.hadoop.mapred.TaskReport;
import org.apache.hadoop.mapreduce.TaskCounter;
import org.apache.hadoop.yarn.client.api.YarnClient;
import org.apache.hadoop.yarn.conf.YarnConfiguration;
import org.apache.hadoop.yarn.exceptions.YarnException;
import org.apache.hadoop.yarn.api.records.ApplicationId;
import org.apache.hadoop.yarn.api.records.ApplicationReport;
import org.apache.hadoop.yarn.api.records.YarnApplicationState;
import org.apache.hadoop.yarn.api.records.FinalApplicationStatus;

public class YarnClientThread {

	 public JobProgress yarnlog(String APPID) throws YarnException, IOException, IllegalArgumentException, InterruptedException {
         JobProgress jobprogress = new JobProgress();
       
        String jobID = null;
        boolean status = false;
        YarnConfiguration conf = new YarnConfiguration();
        YarnClient yarnclient = YarnClient.createYarnClient();
        yarnclient.init(conf);
        yarnclient.start();
       
        JobConf jobconf = new JobConf();
        JobClient jobclient = new JobClient();
        jobclient.init(jobconf);
        Cluster clust = new Cluster(jobconf);
        String[] app = APPID.split("_");
        ApplicationId Appid = null;
        long ts = Long.parseLong(app[1]);
        int id = (int) Long.parseLong(app[2]);
        Appid = ApplicationId.newInstance(ts, id);
        jobID = "job_" + ts + "_" + id;
        try {
        	System.out.println("Status of the running Job");
            while (!status) {
                Thread.sleep(5000);
                ApplicationReport appreport = yarnclient.getApplicationReport(Appid);
                System.out.println("==============================================================================");
                System.out.println("user:" + " " + appreport.getUser());
                System.out.println("ApplicationID:" + " " + appreport.getApplicationId());
                System.out.println("Running JObID::" + jobID);
                System.out.println("Start time of Application:" + " " + appreport.getStartTime());
                System.out.println("url:" + " " + appreport.getTrackingUrl());
                System.out.println("Application ResourceUsageReport:" + " " + appreport.getApplicationResourceUsageReport());

                Job job = clust.getJob(JobID.forName(jobID));
                org.apache.hadoop.mapreduce.Counters couns = job.getCounters();
                Long mapinput = couns.findCounter(TaskCounter.MAP_INPUT_RECORDS).getValue();
                Long mapoutput = couns.findCounter(TaskCounter.MAP_OUTPUT_RECORDS).getValue();
                Long cpums = couns.findCounter(TaskCounter.CPU_MILLISECONDS).getValue();

                @SuppressWarnings("deprecation")
				TaskReport[] mtask = jobclient.getMapTaskReports(jobID);
                for (TaskReport maptask: mtask) {
                	System.out.println("Map Task Reports" + "  " + maptask.getTaskId());
                	System.out.println("Progress :" + maptask.getProgress());
                    System.out.println("Current Status of this Map:" + "  " + maptask.getCurrentStatus());
                }
                @SuppressWarnings("deprecation")
				TaskReport[] rtask = jobclient.getReduceTaskReports(jobID);
                for (TaskReport reducetask: rtask) {
                    System.out.println("Progress :" + reducetask.getProgress());
                    System.out.println(reducetask.getTaskId());
                }
                System.out.println("Application Progress:" + " " + appreport.getProgress() * 100);
                System.out.println("CPU time spent (ms)" + " " + cpums);
                System.out.println("Start time of Application:" + " " + appreport.getFinishTime());
                System.out.println("Map input records count" + " " + mapinput + ":::" + "Map input records count" + " " + mapoutput);
                System.out.println("Final Application Status:" + appreport.getFinalApplicationStatus());
                System.out.println("Application State:" + " " + appreport.getYarnApplicationState());
                jobprogress.ApplicationID = appreport.getApplicationId().toString();
                jobprogress.ApplicationProgress =  appreport.getProgress() * 100;
                jobprogress.url =appreport.getTrackingUrl();
                jobprogress.StartTime =appreport.getStartTime();
                jobprogress.FinalApplicationStatus=appreport.getFinalApplicationStatus();
                jobprogress.YarnApplicationState=appreport.getYarnApplicationState();
                jobprogress.MapInputRecords=mapinput;
                jobprogress.MapOutputRecords= mapoutput;
                if ((appreport.getYarnApplicationState().equals(
                            YarnApplicationState.FINISHED) ||
                        appreport.getFinalApplicationStatus().equals(
                            FinalApplicationStatus.SUCCEEDED) ||
                        appreport.getFinalApplicationStatus().equals(
                            FinalApplicationStatus.FAILED) ||
                        appreport.getFinalApplicationStatus().equals(
                            FinalApplicationStatus.KILLED))) {
                    System.out.println("Job is Successfully Completed");
                    status = true;
                }
            }
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        System.out.println("print yarn "+" "+jobprogress);
       return jobprogress;
    }
}