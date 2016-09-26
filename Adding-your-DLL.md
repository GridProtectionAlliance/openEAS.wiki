[Previous Step](Analytic Intro)

A template which implements inclusion of a DLL is provided the Project Solution under the "Libraries" folder. There are two C# files provided.
* MAServiceSandBoxOperation.cs
* MAServiceSandBoxWriter.cs

Of course, these names can be changed to something more meaningful.  However, the examples below will continue to use these generic names.

Unfortunately, at some point in this process you must write code to obtain the advantages of pulling data directly from openXDA. [TANSTAAFL](https://en.wikipedia.org/wiki/There_ain%27t_no_such_thing_as_a_free_lunch)  Yes, the code is a bit complex.  However, those experienced in working with .NET applications should be able to quickly implement a DLL based examples below. 

## Modifying "Sandbox Operation"

* Override "Prepare"
 * Required: NO
 * Purpose: To preposition static data from the openXDA database in memory to enhance performance.  For example, "event types" as defined in the data base.
 * Pseudo Code: create a dictionary type (look-up table) to hold key-value pairs to associate event-type-ID and event-type-name; execute a query to load this data.

* Override "Execute"
 * Required: YES
 * Purpose: Create input arrays, call DLL, store results in memory

ICF Code Example:
 
       public override void Execute(MeterDataSet meterDataSet)
       {
           CycleDataResource cycleDataResource;
      
           Log.InfoFormat("Processing {0} waveforms from {1}...", meterDataSet.DataSeries.Count, meterDataSet.Meter.Name);
      
           cycleDataResource = meterDataSet.GetResource<CycleDataResource>();
      
           for (int i = 0; i < cycleDataResource.DataGroups.Count; i++)
           {
               int eventID = GetEventID(meterDataSet.FileGroup, cycleDataResource.DataGroups[i]);
      
               if (eventID < 0)
                   continue;
      
               VIDataGroup viDataGroup = cycleDataResource.VIDataGroups[i];
      
               using (MWArray tv = new MWNumericArray(viDataGroup.VA.DataPoints.Count, 1, GetTimeArray(viDataGroup.VA)))
               using (MWArray va = new MWNumericArray(viDataGroup.VA.DataPoints.Count, 1, GetValueArray(viDataGroup.VA)))
               using (MWArray vb = new MWNumericArray(viDataGroup.VB.DataPoints.Count, 1, GetValueArray(viDataGroup.VB)))
               using (MWArray vc = new MWNumericArray(viDataGroup.VC.DataPoints.Count, 1, GetValueArray(viDataGroup.VC)))
               using (MWArray ti = new MWNumericArray(viDataGroup.IA.DataPoints.Count, 1, GetTimeArray(viDataGroup.IA)))
               using (MWArray ia = new MWNumericArray(viDataGroup.IA.DataPoints.Count, 1, GetValueArray(viDataGroup.IA)))
               using (MWArray ib = new MWNumericArray(viDataGroup.IB.DataPoints.Count, 1, GetValueArray(viDataGroup.IB)))
               using (MWArray ic = new MWNumericArray(viDataGroup.IC.DataPoints.Count, 1, GetValueArray(viDataGroup.IC)))
               using (MWArray ovNSPC = new MWNumericArray(Math.Round(viDataGroup.VA.SampleRate / m_systemFrequency)))
               using (MWArray oiNSPC = new MWNumericArray(Math.Round(viDataGroup.IA.SampleRate / m_systemFrequency)))
               using (Class1 class1 = new Class1())
               {
                   MWArray[] arrays = class1.frootICFDmodule(9, tv, va, vb, vc, ti, ia, ib, ic, ovNSPC, oiNSPC);
      
                   try
                   {
                       ICFResult result = new ICFResult();
      
                       result.EventID = eventID;
                       result.IsDataError = Convert.ToBoolean(arrays[0].ScalarAsObject());
                       result.ICFState = (ICFState)Convert.ToInt32(arrays[1].ScalarAsObject());
                       result.ConfidenceLevel = (ConfidenceLevel)Convert.ToInt32(arrays[2].ScalarAsObject());
                       result.Phase = (char)('A' + Convert.ToInt32(arrays[3].ScalarAsObject()) - 1);
                       result.EventCount = Convert.ToInt32(arrays[4].ScalarAsObject());
                       result.Events = new ICFEvent[result.EventCount];
      
                       for (int evt = 0; evt < result.EventCount; evt++)
                       {
                           result.Events[evt] = new ICFEvent();
                           result.Events[evt].PhaseAngle = Convert.ToDouble(arrays[5][1, 1 + evt].ScalarAsObject());
                           result.Events[evt].Time = Convert.ToDouble(arrays[6][1, 1 + evt].ScalarAsObject());
                           result.Events[evt].DurationCycles = Convert.ToDouble(arrays[7][1, 1 + evt].ScalarAsObject());
                           result.Events[evt].PeakFaultCurrent = Convert.ToDouble(arrays[8][1, 1 + evt].ScalarAsObject());
                       }
      
                       m_results.Add(result);
                   }
                   finally
                   {
                       foreach (MWArray array in arrays)
                           array.Dispose();
                   }
               }
           }
       }

CSA Code Example:

        public override void Execute(MeterDataSet meterDataSet)
        {
            CycleDataResource cycleDataResource;
            Log.InfoFormat("Processing {0} waveforms from {1}...", meterDataSet.DataSeries.Count, meterDataSet.Meter.Name);
            cycleDataResource = meterDataSet.GetResource<CycleDataResource>();
            // Execute data analysis

            // default data for dll call
            int numArgsOut = 8;          // Or 15 for specific purposes
            int isMonLoc_at_CapCSW = 0;  // Or 1 for specific purposes
            double fundf = 60.0;         // or 50 depending on location - unit is Herz
            double vTHDLimit = 5.0; // default is 5 percent
            double unbalLimit = 10.0; // default is 10 percent
            int capGrounding = 1; // default is 1
            double refQ3 = 0.0;
            double normal_upper = 15.0; // default value
            double normal_lower = -15.0; // default value
            double premature_upper = normal_lower;
            double premature_lower = -90.0; // default value
            double delayed_lower = normal_upper;
            double delayed_upper = 90.0; // default value
            double[] syncParsInit = { normal_upper, normal_lower, premature_upper, premature_lower, delayed_lower, delayed_upper };
            MWArray syncPars = new MWNumericArray(1, 6, syncParsInit); //#rows,#cols,double[]


            for (int i = 0; i < cycleDataResource.DataGroups.Count; ++i)
            {
                int eventID = GetEventID(meterDataSet.FileGroup, cycleDataResource.DataGroups[i]);

                if(eventID < 0) continue;

                VIDataGroup viDataGroup = cycleDataResource.VIDataGroups[i];

                using (MWArray tv = new MWNumericArray(viDataGroup.VA.DataPoints.Count, 1, GetTimeArray(viDataGroup.VA)))
                using (MWArray va = new MWNumericArray(viDataGroup.VA.DataPoints.Count, 1, GetValueArray(viDataGroup.VA)))
                using (MWArray vb = new MWNumericArray(viDataGroup.VB.DataPoints.Count, 1, GetValueArray(viDataGroup.VB)))
                using (MWArray vc = new MWNumericArray(viDataGroup.VC.DataPoints.Count, 1, GetValueArray(viDataGroup.VC)))
                using (MWArray ti = new MWNumericArray(viDataGroup.IA.DataPoints.Count, 1, GetTimeArray(viDataGroup.IA)))
                using (MWArray ia = new MWNumericArray(viDataGroup.IA.DataPoints.Count, 1, GetValueArray(viDataGroup.IA)))
                using (MWArray ib = new MWNumericArray(viDataGroup.IB.DataPoints.Count, 1, GetValueArray(viDataGroup.IB)))
                using (MWArray ic = new MWNumericArray(viDataGroup.IC.DataPoints.Count, 1, GetValueArray(viDataGroup.IC)))
                using (MWArray ovNSPC = new MWNumericArray(Math.Round(viDataGroup.VA.SampleRate / fundf)))
                using (MWArray oiNSPC = new MWNumericArray(Math.Round(viDataGroup.IA.SampleRate / fundf)))
                using (Class1 class1 = new Class1())
                {
                    MWArray[] arrays = class1.frootCapSwitch(numArgsOut, isMonLoc_at_CapCSW, fundf, tv, va, vb, vc, ti, ia, ib, ic, ovNSPC, oiNSPC, vTHDLimit, unbalLimit, capGrounding, refQ3, syncPars);

                    try
                    {
                        CSAResult result = new CSAResult();

                        result.EventID = eventID;
                        result.IsDataError = (IsDataErr)Convert.ToInt32(arrays[0].ScalarAsObject());
                        result.IsCapSwitch = (IsCapSwitch)Convert.ToInt32(arrays[1].ScalarAsObject());
                        result.IsCapSwitchCondL = (IsCapSwitchCondL)Convert.ToInt32(arrays[2].ScalarAsObject());
                        result.OutFrequency = Convert.ToDouble(arrays[3].ScalarAsObject());
                        result.OutVoltagesMax = Convert.ToDouble(arrays[4][1].ScalarAsObject());
                        result.OutVoltagesMean = Convert.ToDouble(arrays[4][2].ScalarAsObject());
                        result.OutQConditionRPBFlag = (OutQConditionRPBFlag)Convert.ToInt32(arrays[5][1].ScalarAsObject());
                        result.OutQConditionMRPC = Convert.ToDouble(arrays[5][2].ScalarAsObject()); 
                        result.OutQConditionRPCA = Convert.ToDouble(arrays[5][3].ScalarAsObject());
                        result.OutQConditionRPCB = Convert.ToDouble(arrays[5][4].ScalarAsObject());
                        result.OutQConditionRPCC = Convert.ToDouble(arrays[5][5].ScalarAsObject());
                        result.OutQConditionMPFI = Convert.ToDouble(arrays[5][6].ScalarAsObject());
                        result.OutQConditionPFA = Convert.ToDouble(arrays[5][7].ScalarAsObject());
                        result.OutQConditionPFB = Convert.ToDouble(arrays[5][8].ScalarAsObject());
                        result.OutQConditionPFC = Convert.ToDouble(arrays[5][9].ScalarAsObject());
                        result.OutRestrikeFlag = (OutRestrike)Convert.ToInt32(arrays[6][1].ScalarAsObject());
                        result.OutRestrikeNum = Convert.ToInt32(arrays[6][2].ScalarAsObject());
                        result.OutRestrikePHA = (OutRestrike)Convert.ToInt32(arrays[6][3].ScalarAsObject());
                        result.OutRestrikePHB = (OutRestrike)Convert.ToInt32(arrays[6][4].ScalarAsObject());
                        result.OutRestrikePHC = (OutRestrike)Convert.ToInt32(arrays[6][5].ScalarAsObject());
                        result.OutVTHDFlag = (OutVTHD)Convert.ToInt32(arrays[7][1].ScalarAsObject());
                        result.OutVTHDBefore = Convert.ToDouble(arrays[7][2].ScalarAsObject());
                        result.OutVTHDAfter = Convert.ToDouble(arrays[7][3].ScalarAsObject());
                        result.OutVthDIncrease = Convert.ToDouble(arrays[7][4].ScalarAsObject());

                        m_results.Add(result);
                    }
                    finally
                    {
                        foreach (MWArray array in arrays)
                            array.Dispose();
                    }
                }
            }
        }

* Override "Load"
 * Required: YES
 * Purpose: Move results from memory to the table created in openXDA that hold results


ICF Code Example:

        public override void Load(DbAdapterContainer dbAdapterContainer)
        {
            int resultsCount = m_results.Count;
            int resultID;

            using (AdoDataConnection connection = new AdoDataConnection(dbAdapterContainer.Connection, typeof(SqlDataAdapter), false))
            {
                foreach (ICFResult result in m_results)
                {
                    connection.ExecuteNonQuery("INSERT INTO ICFResult(EventID, IsDataError, ICFState, ConfidenceLevel, Phase, EventCount) VALUES({0}, {1}, {2}, {3}, {4}, {5})", result.EventID, result.IsDataError, result.ICFState.ToString(), result.ConfidenceLevel.ToString(), result.Phase, result.EventCount);
                    resultID = connection.ExecuteScalar<int>("SELECT @@IDENTITY");

                    foreach (ICFEvent evt in result.Events)
                        connection.ExecuteNonQuery("INSERT INTO ICFEvent(ICFResultID, PhaseAngle, Time, DurationCycles, PeakFaultCurrent) VALUES({0}, {1}, {2}, {3}, {4})", resultID, evt.PhaseAngle, evt.Time, evt.DurationCycles, evt.PeakFaultCurrent);
                }
            }

            Log.InfoFormat("{0} results written to the database.", resultsCount);
        }


CSA Code Example:

        public override void Load(DbAdapterContainer dbAdapterContainer)
        {
            // Write analysis results to the database
            int resultsCount = m_results.Count;
            int resultID;

            using (AdoDataConnection connection = new AdoDataConnection(dbAdapterContainer.Connection, typeof(SqlDataAdapter), false))
            {
                foreach (CSAResult result in m_results)
                {
                    connection.ExecuteNonQuery("INSERT INTO CSAResult(EventID, IsDataError, IsCapSwitch, IsCapSwitchCondL, OutFrequency, OutVoltagesMax, OutVoltagesMean," +
                        "OutQConditionRPBFlag, OutQConditionMRPC, OutQConditionRPCA, OutQConditionRPCB, OutQConditionRPCC, OutQConditionMPFI, OutQConditionPFA, OutQConditionPFB, OutQConditionPFC," +
                        " OutRestrikeFlag, OutRestrikeNum, OutRestrikePHA, OutRestrikePHB, OutRestrikePHC, OutVTHDFlag, OutVTHDBefore, OutVTHDAfter, OutVTHDIncrease) VALUES({0}, {1}, {2}, {3}, {4}, {5},"+
                        "{6},{7},{8},{9},{10},{11},{12},{13},{14},{15},{16},{17},{18},{19},{20},{21},{22},{23},{24})", result.EventID, result.IsDataError.ToString(), result.IsCapSwitch.ToString(), result.IsCapSwitchCondL.ToString(), result.OutFrequency, result.OutVoltagesMax,
                        result.OutVoltagesMean, result.OutQConditionRPBFlag.ToString(), result.OutQConditionMRPC, result.OutQConditionRPCA, result.OutQConditionRPCB, result.OutQConditionRPCB, 
                        result.OutQConditionMPFI, result.OutQConditionPFA, result.OutQConditionPFB, result.OutQConditionPFC, result.OutRestrikeFlag.ToString(), result.OutRestrikeNum, result.OutRestrikePHA.ToString(),
                        result.OutRestrikePHB.ToString(), result.OutRestrikePHC.ToString(), result.OutVTHDFlag.ToString(), result.OutVTHDBefore, result.OutVTHDAfter, result.OutVthDIncrease);
                    resultID = connection.ExecuteScalar<int>("SELECT @@IDENTITY");

                }
            }

            Log.InfoFormat("{0} results written to the database.", resultsCount);
        }


## Modifying "Sandbox Writer"

While the Sandbox Writer is not required, it is included as a point where results held in memory (see processes above) can be exported to other systems such as creation of a email.  It has its origins in openXDA.  Those wanting to use this method can browse openXDA code for examples.

[Next Step](Dashboard Integration)

***

[Home](Home) --- [Benefits](Benefits) --- [Analytic Intro](Analytics Intro)