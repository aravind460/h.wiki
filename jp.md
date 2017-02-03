package com.citi.db.sqoopimp;

public class JobProgress {
	public  String  ApplicationID;
	public  String  url;
	public  float  ApplicationProgress;
	public  long StartTime;
	public String MapTaskId;
	public String MapTaskProgress;
	public org.apache.hadoop.yarn.api.records.FinalApplicationStatus FinalApplicationStatus;
	public org.apache.hadoop.yarn.api.records.YarnApplicationState YarnApplicationState;
	public long MapInputRecords;
	public long MapOutputRecords;
	
	
	/*public String isDone ;
	
	public String isDone() {
		return isDone;
	}
	public void setDone(String isDone) {
		this.isDone = isDone;
	}*/
	public String getMapTaskId() {
		return MapTaskId;
	}
	public void setMapTaskId(String mapTaskId) {
		MapTaskId = mapTaskId;
	}
	public String getMapTaskProgress() {
		return MapTaskProgress;
	}
	public void setMapTaskProgress(String mapTaskProgress) {
		MapTaskProgress = mapTaskProgress;
	}
	public org.apache.hadoop.yarn.api.records.FinalApplicationStatus getFinalApplicationStatus() {
		return FinalApplicationStatus;
	}
	public void setFinalApplicationStatus(org.apache.hadoop.yarn.api.records.FinalApplicationStatus finalApplicationStatus) {
		FinalApplicationStatus = finalApplicationStatus;
	}
	public org.apache.hadoop.yarn.api.records.YarnApplicationState getYarnApplicationState() {
		return YarnApplicationState;
	}
	public void setYarnApplicationState(org.apache.hadoop.yarn.api.records.YarnApplicationState yarnApplicationState) {
		YarnApplicationState = yarnApplicationState;
	}
	public long getMapInputRecords() {
		return MapInputRecords;
	}
	public void setMapInputRecords(long mapInputRecords) {
		MapInputRecords = mapInputRecords;
	}
	public long getMapOutputRecords() {
		return MapOutputRecords;
	}
	public void setMapOutputRecords(long mapOutputRecords) {
		MapOutputRecords = mapOutputRecords;
	}
	
	
	public long getStartTime() {
		return StartTime;
	}
	public void setStartTime(long startTime) {
		StartTime = startTime;
	}
	public String getApplicationID() {
		return ApplicationID;
	}
	public void setApplicationID(String applicationID) {
		ApplicationID = applicationID;
	}
	public String getUrl() {
		return url;
	}
	public void setUrl(String url) {
		this.url = url;
	}
	public float getApplicationProgress() {
		return ApplicationProgress;
	}
	public void setApplicationProgress(float applicationProgress) {
		ApplicationProgress = applicationProgress;
	}
	
	
	
	

}
