[gff0276n@bdgtproxy02i1d naga]$ cat test.sh
#!/bin/bash
################################################################################
#
# Name:  RunScript
#
# Usage:

declare Version="1.0.0"
ProgramName="$(basename $0)"
#
################################################################################
#
##  Script options
#######################################################################################
#
# Parse the command line parameters.
#

while getopts t:g:j:f:m:b:a:D:S:h:o:O:p:s:u:D:S:k opt; do
  case $opt in
# "a" is short for Application
    a  ) PasswordFileApplication=$OPTARG ;;
# "b" is short for Hive database name
    b  ) HDDBName=$OPTARG ;;
# "m" is short for number of mappers
    m  ) MapperNumber=$OPTARG ;;
# "f" is short for File format
    f  ) FileFormat=$OPTARG ;;
# "g" is short for split by column name
    g  ) SplitbyAmp=$OPTARG ;;
# "j" is short for split by column name
    j  ) SplitCol=$OPTARG ;;
# "h" is short for help
    h  ) echo -e "usage: ${usage}" ;
         exit 0 ;;
# "o" is short for operating system user
    o  ) PasswordFileOSuser=$OPTARG ;;
# "O" is short for Output file name
    O  ) OutputFileName=$OPTARG ;;
# "p" is short for password file
    p  ) PasswordFile=$OPTARG ;;
# "s" is short for (Teradata) system
    s  ) TeradataSystem=$OPTARG ;;
# "u" is short for (Teradata) user
    u  ) TeradataUser=$OPTARG ;;
# "S" is short for Teradata Source table name
    S  ) TDSourceTbl=$OPTARG ;;
# "D" is short for (Teradata) user
    D  ) HV_Dest_Tbl=$OPTARG ;;

  esac
done
#


#export ENGINE_PID=`ps -ef| grep ${PasswordFileApplication} | grep -v grep  |cut -d" " -f2`
#echo " Application Process id :  ${ENGINE_PID}"


naga=/home/gff0276n/naga
LOG_FILE=$naga/log/logfile.log
PASS_FILE=$naga/passfile
TARGET_DIR=/user/gff0276n/${TDSourceTbl}_`date +"%Y-%m-%d_%H%M%S"`

#echo " Target Directory in Hive  : ${TARGET_DIR} "

#echo " OPT arguments : = \"${*}\""
# Diplay the parameters to be used at runtime.


echo "==============================================================" >> ${LOG_FILE}
echo "${ProgramName}:INFO:  ${ProgramName} is starting at $(date)."  >> ${LOG_FILE}
echo "${ProgramName}:INFO:  Parameters in Effect:"  >> ${LOG_FILE}

echo "${ProgramName}:INFO:              Operating System User Name = \"${PasswordFileOSuser}\"" >> ${LOG_FILE}
echo "${ProgramName}:INFO:                      Password File Name = \"${PasswordFile}\"" >> ${LOG_FILE}
echo "${ProgramName}:INFO:              Teradata System File Name = \"${TeradataSystem}\"" >> ${LOG_FILE}
echo "${ProgramName}:INFO:                     Teradata User Name = \"${TeradataUser}\"" >> ${LOG_FILE}
echo "${ProgramName}:INFO:                     Teradata User Name = \"${TeradataUser}\"" >> ${LOG_FILE}
echo "${ProgramName}:INFO:              Teradata Source Table Name = \"${TDSourceTbl}\"" >> ${LOG_FILE}
echo "${ProgramName}:INFO:                 Hive Destination Table Name = \"${HV_Dest_Tbl}\"" >> ${LOG_FILE}
echo "${ProgramName}:INFO:                 Hive Database Name = \"${HDDBName}\"" >> ${LOG_FILE}
echo "${ProgramName}:INFO:                 Total num-mappers = \"${MapperNumber}\"" >> ${LOG_FILE}
echo "${ProgramName}:INFO:                 File Format = \"${FileFormat}\"" >> ${LOG_FILE}
echo "${ProgramName}:INFO:                 Split by Column  = \"${SplitCol}\"" >> ${LOG_FILE}
echo "${ProgramName}:INFO:                 Split by Amp  = \"${SplitbyAmp}\"" >> ${LOG_FILE}
echo "${ProgramName}:INFO:                 Password File Application Name = \"${PasswordFileApplication}\"" >> ${LOG_FILE}
echo "=============================================================="


eval TeradataSystemFile="$naga/Teradata.conf"

#echo ${TeradataSystemFile}
#echo ${TeradataSystem}
i=`cat ${TeradataSystemFile} | grep ${TeradataSystem}`
#echo " Teradata config file $i "
 export TDUSER=${TeradataUser}
 export TDHOST= ${23}
 #`echo $i | cut -f1 -d:`
 export TDDATABASE=`echo $i | cut -f2 -d:`
 export TDEHOST=`echo $i | cut -f3 -d:`
 export TDPASSWORD=`cat ${PASS_FILE} | grep ${TeradataUser} | cut -f2 -d:`
#Check for success in decrypting the password.  Abort if not available.
     if [ ! -z "${TDPASSWORD}" ]; then
          echo "${ProgramName}:INFO:                     Teradata User Name = \"${TDUSER}\"" >> ${LOG_FILE}
          echo "${ProgramName}:INFO:                     Teradata Host Name = \"${TDHOST}\"" >> ${LOG_FILE}
          echo "${ProgramName}:INFO:                 Teradata Database Name = \"${TDDATABASE}\"" >> ${LOG_FILE}
          echo "${ProgramName}:INFO:             Teradata \"Short Host Name\" = \"${TDEHOST}\"" >> ${LOG_FILE}
          echo "${ProgramName}:INFO:             Teradata \"Short password\" = \"${TDPASSWORD}\"" >> ${LOG_FILE}
#echo "${ProgramName}:ERROR: Unable to retrieve encrypted password.  Aborting..."  >> ${LOG_FILE}
#       exit 99
     fi

JDBCURL=jdbc:teradata://$TDHOST/DATABASE=${TDDATABASE}
CODE_CLASSPATH="/home/gff0276n/lib/sqoop-connector-teradata-1.2c5.jar,/home/gff0276n/lib/terajdbc4.jar,/home/gff0276n/lib/tdgssconfig.jar"

#source ${naga}/set_env.ksh

sqoop_connect="sqoop import \
-libjars ${CODE_CLASSPATH} \
--driver com.teradata.jdbc.TeraDriver \
--connect $JDBCURL \
--table $TDSourceTbl \
--hive-table ${HDDBName}.${HV_Dest_Tbl} \
--username $TDUSER \
--password $TDPASSWORD \
--target-dir $TARGET_DIR \
--create-hive-table \
--hive-overwrite \
 "

##### --Number of Mappers

if [  -z ${MapperNumber} ]; then
echo "${ProgramName}:INFO:                 Total num-mappers is not specified " >> ${LOG_FILE}
sqoop_connect1=${sqoop_connect}
else
sqoop_connect1="${sqoop_connect}  --num-mappers  ${MapperNumber} "
fi

#echo " sqoop connect is :   ${sqoop_connect1} "

###### --File Format
if [  -z ${FileFormat} ]; then
    echo -e "${ProgramName}: File format variable is not passed -f option : " >> ${LOG_FILE}
    sqoop_connect2="${sqoop_connect1}"
else

    case ${FileFormat} in
        # "av" is short for Application
        av  ) sqoop_connect2="${sqoop_connect1}  --as-avrodatafile" ;;
        # "pa" is short for Hive database name
        pa  ) sqoop_connect2="${sqoop_connect1}  --as-parquetfile" ;;
        # "se" is short for Hive database name
        se  ) sqoop_connect2="${sqoop_connect1}  --as-sequencefile" ;;
        # "tx" is short for Hive database name
        tx  ) sqoop_connect2="${sqoop_connect1}  --as-textfile" ;;
        *   )  sqoop_connect2="${sqoop_connect1}" ;
              echo "${ProgramName}:INFO:  Default File Format has been selected " >> ${LOG_FILE};;
    esac
fi


##### --split-by column name

if [  -z ${SplitCol} ]; then
echo "${ProgramName}:INFO:                 Split by Column is not specified " >> ${LOG_FILE}
sqoop_connect3=${sqoop_connect2}
else
sqoop_connect3="${sqoop_connect2}  --split-by  ${SplitCol} "
fi

#### --
if [  -z ${SplitbyAmp} ]; then
echo "${ProgramName}:INFO:                 Split by Amp is not specified " >> ${LOG_FILE}
sqoop_connect4=${sqoop_connect3}
else
sqoop_connect4="${sqoop_connect3}  -- --input-method  ${SplitbyAmp} "
fi

echo " sqoop connect is :   ${sqoop_connect4} "

${sqoop_connect4}
${sqoop_connect4}>${OutputFileName}.`date +"%Y-%m-%d_%H%M%S"`.stdout 2>&1
 RC=$?

     echo "${ProgramName}:INFO:  `date` : Return Code = \"${RC}\" from host \"${TDHOST}\" database \"${TDDATABASE}\" as \"${TDUSER}\"" >> ${LOG_FILE}
     if [ ${RC} != "0" ]
     then

          echo "${ProgramName}:ERROR:  sqoop import command failed with the below error code ...."  >> ${LOG_FILE}
          echo "${ProgramName}:ERROR:  Job aborted on  \"${TDHOST}\" database \"${TDDATABASE}\" as \"${TDUSER}\"" >> ${LOG_FILE}

          echo "==========================End of the script====================================" >> ${LOG_FILE}
          exit ${RC}
     else
        echo "${ProgramName}:INFO:  sqoop import command is successfully completed... at $(date)."  >> ${LOG_FILE}

        echo "${ProgramName}:INFO:  ${ProgramName} is Ending at $(date)."  >> ${LOG_FILE}

        echo "==========================End of the script====================================" >> ${LOG_FILE}

    fi

echo "${ProgramName}:INFO:  ${ProgramName} is Ending at $(date)."  >> ${LOG_FILE}
echo "==========================End of the script====================================" >> ${LOG_FILE}