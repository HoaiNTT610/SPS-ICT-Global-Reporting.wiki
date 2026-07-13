<pre>
-- 1. Xóa hàm cũ nếu đã tồn tại (Lưu ý sửa đúng tên hàm của bạn)
DROP FUNCTION IF EXISTS [dbo].[Get_store_content];
GO

-- 2. Tạo hàm mới với cú pháp chuẩn
CREATE FUNCTION [dbo].[Get_store_content] (
    @store_content NVARCHAR(MAX)
)
RETURNS NVARCHAR(MAX) -- Sửa: Bỏ tên biến ở đây, chỉ giữ lại kiểu dữ liệu
AS
BEGIN
    -- Khai báo biến phụ để lưu chuỗi kết quả trả về
    DECLARE @Result NVARCHAR(MAX) = N'';

    -- 1. Tìm vị trí của SELECT hoặc UPDATE đầu tiên
    DECLARE @pos_start INT;
    DECLARE @pos_select INT = CHARINDEX('SELECT ', @store_content); -- Bỏ dấu cách sau chữ để bắt chính xác hơn
    DECLARE @pos_update INT = CHARINDEX('UPDATE ', @store_content);

    SET @pos_start = CASE 
        WHEN @pos_select > 0 AND (@pos_update = 0 OR @pos_select < @pos_update) THEN @pos_select
        WHEN @pos_update > 0 AND (@pos_select = 0 OR @pos_update < @pos_select) THEN @pos_update
        ELSE 0
    END;

    -- 2. Tìm chính xác cụm 'END' cuối cùng (bằng cách tìm 'DNE' trong chuỗi đảo ngược)
    DECLARE @pos_dne_in_reverse INT = CHARINDEX('DNE', REVERSE(@store_content));
    DECLARE @pos_end_last INT;

    -- Công thức chuẩn để tính vị trí ngay TRƯỚC chữ E của chữ END cuối cùng
    SET @pos_end_last = LEN(@store_content) - @pos_dne_in_reverse - 1;

    -- 3. Cắt chuỗi và gán vào biến thay vì SELECT trực tiếp
    IF @pos_start > 0 AND @pos_dne_in_reverse > 0 AND @pos_start < @pos_end_last
    BEGIN
        SET @Result = SUBSTRING(@store_content, @pos_start, @pos_end_last - @pos_start + 1);
    END
    ELSE
    BEGIN
        SET @Result = N'Không tìm thấy cấu trúc SELECT/UPDATE hoặc END hợp lệ';
    END

    -- Bắt buộc phải có lệnh RETURN giá trị ở cuối hàm Scalar
    RETURN @Result;
END;
GO
</pre>

<pre>
DROP FUNCTION IF EXISTS [dbo].[SplitString] 
GO
CREATE FUNCTION [dbo].[SplitString] (
    @input NVARCHAR(MAX),
    @delimiter CHAR(1)
)
RETURNS @output TABLE(order_no INT, value NVARCHAR(MAX))
AS
BEGIN
    DECLARE 
        @start INT = 1,
        @i INT = 1,
        @pos INT = 1,
        @level INT = 0,
        @char NCHAR(1);

    WHILE @pos <= LEN(@input)
    BEGIN
        SET @char = SUBSTRING(@input, @pos, 1);

        -- Đếm ngoặc
        IF @char = '(' SET @level = @level + 1;
        IF @char = ')' SET @level = @level - 1;

        -- Gặp delimiter ngoài ngoặc
        IF @char = @delimiter AND @level = 0
        BEGIN
            INSERT INTO @output(order_no, value)
            VALUES
            (
                @i,
                LTRIM(RTRIM(SUBSTRING(@input, @start, @pos - @start)))
            );

            SET @start = @pos + 1;
            SET @i = @i + 1;
        END

        SET @pos = @pos + 1;
    END

    -- Phần tử cuối
    INSERT INTO @output(order_no, value)
    VALUES
    (
        @i,
        LTRIM(RTRIM(SUBSTRING(@input, @start, LEN(@input))))
    );

    RETURN;
END
GO
DECLARE @tblrun000010 TABLE (
    run_order INT IDENTITY(1,1),
    store_name VARCHAR(255), 
    store_type VARCHAR(255), 
    input_param VARCHAR(255), 
    parent_store_name VARCHAR(255)
);

 
	
insert into @tblrun000010 (store_name, store_type, input_param, parent_store_name)
select 'PRO_Update_SPS_TD_Profitcenter_Line_Items_EBIT_KKRS_1000_actMonth_7210230010_PCvon72102nach72109', 'UPDATE', '@Lauf_ID, @DML_Macro', '000014_M_ICT_Costs_Result_Tables_Add_Source_Tables_Aggregated'
union all
select 'PRO_Update_SPS_TD_Profitcenter_Line_Items_EBIT_KKRS_1000_actMonth_TD_00_Waehrung_BuKrs_Num', 'UPDATE', '@Lauf_ID, @DML_Macro', '000014_M_ICT_Costs_Result_Tables_Add_Source_Tables_Aggregated'
union all
select 'PRO_Update_SPS_TD_Profitcenter_Line_Items_EBIT_KKRS_1314_actMonth_TD_00_Tradingpartner', 'UPDATE', '@Lauf_ID, @DML_Macro', '000014_M_ICT_Costs_Result_Tables_Add_Source_Tables_Aggregated' 
union all
select 'PRO_Add_000120_Source_KKRS_1000_actMonth_TransactionLineItem_Sum', 'INSERT', '@Scenario_1, @Lauf_ID, @DML_Macro', '000014_M_ICT_Costs_Result_Tables_Add_Source_Tables_Aggregated'  
union all
select 'PRO_Add_000125_Source_KKRS_1000_actMonth_Sec_CostCenters_Sum', 'INSERT', '@Scenario_1, @Lauf_ID, @DML_Macro', '000014_M_ICT_Costs_Result_Tables_Add_Source_Tables_Aggregated'   
union all
select 'PRO_Add_000126_Source_KKRS_1000_actMonth_Sec_Orders_Sum', 'INSERT', '@Scenario_1, @Lauf_ID, @DML_Macro', '000014_M_ICT_Costs_Result_Tables_Add_Source_Tables_Aggregated'   
union all
select 'PRO_Add_000160_Source_KKRS_1000_Sum', 'INSERT', '@Scenario_1, @Lauf_ID, @DML_Macro', '000014_M_ICT_Costs_Result_Tables_Add_Source_Tables_Aggregated'   
union all
select 'PRO_Add_000170_Source_KKRS_1000_fixed_working_assets', 'INSERT', '@Scenario_1, @Lauf_ID, @DML_Macro', '000014_M_ICT_Costs_Result_Tables_Add_Source_Tables_Aggregated'   
union all
select 'PRO_Add_000210_Source_KKRS_1314_actMonth_TransactionLineItem', 'INSERT', '@Lauf_ID, @DML_Macro', '000014_M_ICT_Costs_Result_Tables_Add_Source_Tables_Aggregated'  
union all
select 'PRO_Add_000220_Source_KKRS_1314_actMonth_TransactionLineItem_Sum', 'INSERT', '@Scenario_1, @Lauf_ID, @DML_Macro', '000014_M_ICT_Costs_Result_Tables_Add_Source_Tables_Aggregated'  
union all
select 'PRO_Add_000260_Source_KKRS_1314_Sum', 'INSERT', '@Scenario_1, @Lauf_ID, @DML_Macro', '000014_M_ICT_Costs_Result_Tables_Add_Source_Tables_Aggregated'  
union all
select 'PRO_Add_000560_Source_KKRS_5000_Sum', 'INSERT', '@Scenario_1, @Lauf_ID, @DML_Macro', '000014_M_ICT_Costs_Result_Tables_Add_Source_Tables_Aggregated'   
union all
select 'PRO_Add_000660_Source_KKRS_6000_Sum', 'INSERT', '@Scenario_1, @Lauf_ID, @DML_Macro', '000014_M_ICT_Costs_Result_Tables_Add_Source_Tables_Aggregated'   
union all
select 'PRO_Add_000700_Source_SPS_TD_50_COEPR_Statistical_Keys', 'INSERT', '@Scenario_1, @Lauf_ID, @DML_Macro', '000014_M_ICT_Costs_Result_Tables_Add_Source_Tables_Aggregated'   
union all
select 'PRO_Add_000701_Source_SPS_TD_60_Capex', 'INSERT', '@Scenario_1, @Lauf_ID, @DML_Macro', '000014_M_ICT_Costs_Result_Tables_Add_Source_Tables_Aggregated'   
union all
select 'PRO_Add_000900_Source_Budget_Booklet_P3', 'INSERT', '@Scenario_2, @Lauf_ID, @DML_Macro', '000014_M_ICT_Costs_Result_Tables_Add_Source_Tables_Aggregated'  
union all
select 'PRO_Add_000930_Source_Forecast', 'INSERT', '@Lauf_ID, @DML_Macro', '000014_M_ICT_Costs_Result_Tables_Add_Source_Tables_Aggregated'  
union all
select 'PRO_Add_000940_Source_Forecast_premonth_Sum', 'INSERT', '@Scenario_3, @Lauf_ID, @DML_Macro', '000014_M_ICT_Costs_Result_Tables_Add_Source_Tables_Aggregated'  
union all
select 'PRO_Add_000961_Source_KKRS_888_ICT_Findings_Sum', 'INSERT', '@Scenario_1, @Lauf_ID, @DML_Macro', '000014_M_ICT_Costs_Result_Tables_Add_Source_Tables_Aggregated'  
union all
select 'PRO_Add_000970_Source_actMonth_Workforce_ICT', 'INSERT', '@Scenario_1, @Scenario_2, @Scenario_3, @Lauf_ID, @DML_Macro', '000014_M_ICT_Costs_Result_Tables_Add_Source_Tables_Aggregated'  
union all
select 'PRO_Add_000990_GeT_Dwh_Info', 'INSERT', '', '000014_M_ICT_Costs_Result_Tables_Add_Source_Tables_Aggregated' 



 
union all SELECT'PRO_Update_SPS_TD_00_Profitcenter_1000_A_SPS_MD_010_Costcenter', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All'

UNION ALL SELECT'PRO_Update_SPS_TD_00_Profitcenter_1005_A_SPS_MD_05_Orders', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 

UNION ALL SELECT'PRO_Update_SPS_TD_00_Profitcenter_1010_A_SPS_MD_04_Profitcenter', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 

UNION ALL SELECT'PRO_Update_SPS_TD_00_Profitcenter_1015_A_SPS_MD_000_GL_Accounts', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 

UNION ALL SELECT'PRO_Update_SPS_TD_00_Profitcenter_1034_SPS_MD_04_Profitcenter_Partner', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 

UNION ALL SELECT'PRO_Update_SPS_MD_20_Kreditoren_1042_MD_20_Name_Extended', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 

UNION ALL SELECT'PRO_Update_SPS_TD_00_Profitcenter_1043_SPS_MD_20_Kreditoren', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 

UNION ALL SELECT'PRO_Update_SPS_TD_00_Profitcenter_1044_SPS_MD_20_Kreditoren_B999', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 

UNION ALL SELECT'PRO_Update_SPS_TD_00_Profitcenter_1045_SPS_MD_20_Kreditoren_Post_CH', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All'

UNION ALL SELECT'PRO_Update_SPS_TD_00_Profitcenter_1046_SPS_MD_20_KKRS_5000_578_B999', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 

UNION ALL SELECT'PRO_Update_SPS_TD_00_Profitcenter_1047_SPS_MD_26_PurchaseOrders', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 

UNION ALL SELECT'PRO_Update_SPS_TD_00_Profitcenter_1049_SPS_MD_30_Debitoren', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 

UNION ALL SELECT'PRO_Update_SPS_TD_00_Profitcenter_1050_SPS_MD_30_Debitoren_B999', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 

UNION ALL SELECT'PRO_Update_SPS_TD_00_Profitcenter_1051_SPS_MD_30_Debitoren_Post_CH', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 

UNION ALL SELECT'PRO_Update_SPS_TD_00_Profitcenter_1055_SPS_MD_60_ICT_Manager', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 

UNION ALL SELECT'PRO_Update_SPS_TD_00_Profitcenter_SPS_MD_010_Costcenter_Special', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 
        
UNION ALL SELECT'PRO_Update_SPS_TD_00_Profitcenter_1069_Basket2_IT_CostCenter', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 

UNION ALL SELECT'PRO_Update_SPS_TD_00_Profitcenter_1075_Basket5_Other_ManagementH', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 

UNION ALL SELECT'PRO_Update_SPS_TD_00_Profitcenter_1078_Basket10_PSP_Element', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 

UNION ALL SELECT'PRO_Update_SPS_TD_00_Profitcenter_1081_SPS_MD_61_ICT_Baskets', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 

UNION ALL SELECT'PRO_Update_SPS_TD_00_Profitcenter_2000_SPS_MD_51_CHF_SwissPostGroup_MK_PC_CHF', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 

UNION ALL SELECT'PRO_Update_SPS_TD_00_Profitcenter_2001_SPS_MD_52_CHF_SwissPostGroup_BR', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 

UNION ALL SELECT'PRO_Update_SPS_TD_00_Profitcenter_2010_SPS_MD_55_FiscalYear_CurrencyRates', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 


UNION ALL SELECT 'UPDATE a SET Is_IC_SAP_Trading_Partner = 1 FROM SPS_TD_00_Profitcenter_Line_Items_EBIT a
	INNER JOIN [dbo].[SPS_MD_70_Tradingpartner] b ON a.TD_00_TradingPartner = b.[Trading partner]', 'UPDATE', '','000006_M_ICT_Costs_Result_Tables_Update_All' 


UNION ALL SELECT 'PRO_Update_SPS_TD_00_Profitcenter_3000_A_SPS_MD_000_DWH_Position_PuL', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 


UNION ALL SELECT 'PRO_Update_SPS_TD_00_Profitcenter_3005_A_SPS_MD_000_DWH_Position_PuL_Vietnam_TransCur_VND', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 

UNION ALL SELECT 'PRO_Update_SPS_TD_00_Profitcenter_3010_A_SPS_MD_000_DWH_Position_CM', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 

UNION ALL SELECT 'PRO_Update_SPS_TD_00_Profitcenter_3020_A_SPS_MD_000_DWH_Position_RuC', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 

UNION ALL SELECT 'PRO_Update_SPS_TD_00_Profitcenter_3025_A_SPS_MD_000_DWH_Position_RuC_DWH_Contract_equal_CT_54', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 

UNION ALL SELECT 'PRO_Update_SPS_TD_00_Profitcenter_3030_A_SPS_MD_000_DWH_Position_Capex', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 

UNION ALL SELECT 'PRO_Update_SPS_TD_00_Profitcenter_3050_A_SPS_MD_000_DWH_Period', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All' 

UNION ALL SELECT 'PRO_Update_SPS_TD_00_Profitcenter_1082_SPS_MD_70_ICT_Baskets_999', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All'

UNION ALL SELECT 'PRO_Update_SPS_TD_00_Profitcenter_1090_Update_TD_00_Value_actual_BR_CHF', 'UPDATE', '@Lauf_ID, @DML_Macro','000006_M_ICT_Costs_Result_Tables_Update_All'


drop table if exists #tbloutput
create TABLE #tbloutput (Target_column varchar(255), Source_column varchar(MAX),  run_order INT,
    store_name VARCHAR(255), store_type VARCHAR(255), parent_store_name VARCHAR(255))
declare @i int = 1, @total_run int
declare @run_order INT, @store_name VARCHAR(255), @store_type VARCHAR(255), @parent_store_name VARCHAR(255)

declare @store_content nvarchar(max); 
DECLARE @search_p1 varchar(500), @search_p2 nvarchar(max), @search_p3 nvarchar(max), @search_p4 varchar(500), @key_search varchar(255)

SELECT @total_run= count(1) from @tblrun000010
while @i <= @total_run BEGIN
	select @run_order = run_order, @store_name = store_name, @store_type = store_type, @parent_store_name = parent_store_name
	from @tblrun000010 where run_order = @i

	select @store_content = dbo.fn_RemoveComment(@store_name)
	SET @store_content = REPLACE(@store_content, CHAR(13), ''); -- Xóa ký tự xuống dòng (Carriage Return - \r)
	SET @store_content = REPLACE(@store_content, CHAR(10), ''); -- Xóa ký tự xuống hàng (Line Feed - \n)
	SET @store_content = REPLACE(@store_content, CHAR(9), '');  -- Xóa ký tự Tab
	SET @store_content = replace(@store_content, substring(@store_content, 0, charindex('BEGIN', @store_content, 0)),'')

	if CHARINDEX('Set @StoredProcedure = ''', @store_content) > 0 begin 
		SET @store_content = replace(@store_content, 
			substring(@store_content
			, CHARINDEX('Set @StoredProcedure = ''', @store_content)
			, CHARINDEX('''', @store_content, CHARINDEX('Set @StoredProcedure = ''', @store_content) + len('Set @StoredProcedure = ''')) - CHARINDEX('Set @StoredProcedure = ''', @store_content))
			, ''
			)
	end
	SET @store_content = replace(@store_content, 'SET NOCOUNT ON', '')
	SET @store_content = replace(@store_content, 'Declare @StoredProcedure nvarchar (200)', '')
	SET @store_content = replace(@store_content, 'Declare @TD_99_RowCount int', '') 
	SET @store_content = replace(@store_content, 'Declare @StartTime nvarchar (200)', '')
	SET @store_content = replace(@store_content, 'Declare @TD_99_Run_Time int', '')
	SET @store_content = replace(@store_content, 'Set @TD_99_RowCount = 0', '')
	SET @store_content = replace(@store_content, 'SET @StartTime = SysUTCDateTime()', '')
	SET @store_content = replace(@store_content, 'SET @TD_99_Run_Time = 0', '')

	StartSlipStore:
	SET @search_p1 = ''
	SET @search_p2 = ''
	SET @search_p3 = ''
	SET @search_p4 = ''


	IF CHARINDEX('UPDATE', @store_content) > 0 AND (CHARINDEX('INSERT', @store_content) = 0 OR CHARINDEX('UPDATE', @store_content) < CHARINDEX('INSERT', @store_content))
	SET @key_search = 'UPDATE' 
	ELSE SET @key_search = 'INSERT INTO SPS_TD_00_Profitcenter_Line_Items_EBIT'

	IF @key_search = 'UPDATE' select @search_p1 = substring(@store_content, charindex(@key_search, @store_content, 0) , len(@key_search))
	ELSE select @search_p1 = SUBSTRING(@store_content, CHARINDEX(@key_search, @store_content), (CHARINDEX('(', @store_content, CHARINDEX(@key_search, @store_content) + LEN(@key_search)) - CHARINDEX(@key_search, @store_content)) + 1)
	set @store_content = replace(@store_content, substring(@store_content, 0, charindex(@search_p1, @store_content, 0) + len(@search_p1)), '') 


	IF @search_p1 = 'UPDATE' SET @key_search = 'SET' ELSE SET @key_search = 'SELECT'
	select @search_p2 = substring(@store_content, 0, charindex(@key_search, @store_content, 0))
	set @store_content = replace(@store_content, substring(@store_content, 0, charindex(@key_search, @store_content, 0) + len(@key_search)), '')


	SET @key_search = 'FROM'
	select @search_p3 = substring(@store_content, 0, charindex(@key_search, @store_content, 0))
	set @store_content = replace(@store_content, substring(@store_content, 0, charindex(@key_search, @store_content, 0) + len(@key_search)), '')

	if CHARINDEX('UPDATE', @search_p1) > 0
	BEGIN
		INSERT INTO  #tbloutput (Target_column, Source_column,  run_order, store_name, store_type, parent_store_name)
		SELECT max(case when order_no =1 then value else '' end ) target_column, max(case when order_no =2 then value else '' end ) from_column
			, @run_order, @store_name, @store_type, @parent_store_name
		from(
		SELECT 
			s1.value AS expression, 
			s2.*
		FROM [dbo].[SplitString](@search_p3, ',') AS s1
		CROSS APPLY [dbo].[SplitString](s1.value, '=') AS s2
		) a
		group by expression
	END
	ELSE
	BEGIN
		INSERT INTO  #tbloutput (Target_column, Source_column,  run_order, store_name, store_type, parent_store_name)
		select a.value Ins_column, b.value  Frm_column, @run_order, @store_name, @store_type, @parent_store_name
		from [dbo].[SplitString] (@search_p2,',') a left join [dbo].[SplitString] (@search_p3,',') b on a.order_no = b.order_no
	END


	if CHARINDEX('INSERT', @store_content) > 0
	BEGIN
		SET @key_search = 'INSERT'
		select @search_p4 = substring(@store_content, 0, charindex(@key_search, @store_content, 0))
		set @store_content = replace(@store_content, substring(@store_content, 0, charindex(@key_search, @store_content, 0)), '')
		PRINT 'Quay lai Buoc 1';
		GOTO StartSlipStore;
	END
	else if CHARINDEX('UPDATE', @store_content) > 0
	BEGIN
		SET @key_search = 'UPDATE'
		select @search_p4 = substring(@store_content, 0, charindex(@key_search, @store_content, 0))
		set @store_content = replace(@store_content, substring(@store_content, 0, charindex(@key_search, @store_content, 0)), '')
		PRINT 'Quay lai Buoc 1';
		GOTO StartSlipStore;
	END

	SET @key_search = 'END'
	select @search_p4 = substring(@store_content, 0, charindex(@key_search, @store_content, 0))
	set @store_content = replace(@store_content, substring(@store_content, 0, charindex(@key_search, @store_content, 0) + len(@key_search)), '')


	SET @i = @i + 1 
END





select * from #tbloutput
order by run_order
GO
DROP FUNCTION [dbo].[SplitString]
</pre>

