<pre>
Bước 1: Mở 5 em stored này ra 
PRO_Add_000560_Source_KKRS_5000_Sum
PRO_Add_000660_Source_KKRS_6000_Sum
PRO_Add_000260_Source_KKRS_1314_Sum
PRO_Add_000160_Source_KKRS_1000_Sum
PRO_Add_000940_Source_Forecast_premonth_Sum
Tìm dòng WHERE [TD_00_Fiscalyear] > 2024, comment nó lại
 
Bước 2: mở 000010_M_ICT_Costs_Result_Tables_Create_Aggregated
Comment dòng này lại: 	
EXECUTE [000017_Add_Line_Items_CutOff] @Scenario_1, @Scenario_2, @Scenario_3, @Lauf_ID,@DML_Macro, @DML_Macro_User
</pre>