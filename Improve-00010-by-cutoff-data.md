<pre>
Bước 1: Chỉnh 5 stored này:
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

# cutoff lại cho toàn bộ data
<pre>
- dựa vào cột TD_00_Planversion để biết data được cutoff tại kỳ nào
- Ex: TD_00_Planversion = FC2026_05 tức là data được cutoff tại kỳ 2026.05

truncate table [dbo].[SPS_TD_00_Profitcenter_Line_Items_CutOff]
go
insert into [dbo].[SPS_TD_00_Profitcenter_Line_Items_CutOff](-----------)
select --------
from dbo.SPS_TD_00_Profitcenter_Line_Items_EBIT
where [TD_00_Datenherkunft] in ('[PRO_Add_000560_Source_KKRS_5000_Sum]', '[PRO_Add_000660_Source_KKRS_6000_Sum]'
	, '[PRO_Add_000260_Source_KKRS_1314_Sum]','[PRO_Add_000160_Source_KKRS_1000_Sum]'
	,'[PRO_Add_000940_Source_Forecast_premonth_Sum]'
)
AND TD_00_Fiscalyear <= 2024
</pre>

# cutoff data cho một năm (2025)
<pre>
- dựa vào cột TD_00_Planversion để biết data được cutoff tại kỳ nào
- Ex: TD_00_Planversion = FC2026_05 tức là data được cutoff tại kỳ 2026.05
delete from [dbo].[SPS_TD_00_Profitcenter_Line_Items_CutOff] where TD_00_Fiscalyear = 2025
go
insert into [dbo].[SPS_TD_00_Profitcenter_Line_Items_CutOff](----------------)
select ---------------
from dbo.SPS_TD_00_Profitcenter_Line_Items_EBIT
where [TD_00_Datenherkunft] in ('[PRO_Add_000560_Source_KKRS_5000_Sum]', '[PRO_Add_000660_Source_KKRS_6000_Sum]'
	, '[PRO_Add_000260_Source_KKRS_1314_Sum]','[PRO_Add_000160_Source_KKRS_1000_Sum]'
	,'[PRO_Add_000940_Source_Forecast_premonth_Sum]'
)
AND TD_00_Fiscalyear = 2025
</pre>
<pre>
Sau đó chỉnh 5 stored này ra 
PRO_Add_000560_Source_KKRS_5000_Sum
PRO_Add_000660_Source_KKRS_6000_Sum
PRO_Add_000260_Source_KKRS_1314_Sum
PRO_Add_000160_Source_KKRS_1000_Sum
PRO_Add_000940_Source_Forecast_premonth_Sum
từ WHERE [TD_00_Fiscalyear] > 2024
thành WHERE [TD_00_Fiscalyear] > 2025
</pre>