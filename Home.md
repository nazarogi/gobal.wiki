- 메이븐 저장소
http://mvnrepository.com/artifact/com.fasterxml.jackson.core/jackson-databind/2.6.3

- Spring's Form Tag
http://linuxism.tistory.com/1374

- jquery api
http://api.jquery.com/prop/

-정규식
http://regexlib.com/RETester.aspx?regexp_id=47&Aspx

-스프링 파일업로드
http://blog.naver.com/tkddlf4209/220579290882

-스프링 no cash
http://yangyag.tistory.com/231
http://blog.naver.com/PostView.nhn?blogId=clotho95&logNo=140156397633
http://maen2001.tistory.com/17

- 스프링 한글깨짐
http://stove99.tistory.com/151

- jquery plugin 100
https://www.sitepoint.com/top-100-jquery-plugins-year-2013-part-55/

- 브스트랩
http://getbootstrap.com/getting-started/#download

- https://github.com/
nazarigi/#$0

------------------------jsonp------------------------------------
	    $.ajax({
	        url: vodUrl,
	        data : param,
	        dataType: 'jsonp',
	        jsonpCallback: "myCallback",
	        success: function(data) {
	        	cfHideProgressBar();
	        	fn_SearchAfter(data);
	        },
	        error: function(xhr) {
	        	cfHideProgressBar();
	        	alert("<cmn:tran lbl='오류가 발생했습니다.'/>");
	        }
	      });
----------------------단순 ajax----------------------------------------
	 function fn_ajaxRequest(classCose, instUserSeq){
		var aJax = new devon.xSync("<c:url value="/cop/ser/CrudSerCommAjaxCmd.ajax" />"); 
		aJax.addQuery("fncName"  , "fn_ajaxRequest");            	
		aJax.addQuery("queryType"  , "LGC_AJAX_CRUD");
		aJax.addQuery("crud"  , "R");
		aJax.addQuery("rQueryName"  , "/cop/cos/retrieveTestOpen");   
		
		aJax.addQuery("courseCode" , document.getElementsByName("courseCodeforClass")[i].value);
		aJax.addQuery("classCode"  , document.getElementsByName("classCodeList")[i].value);
		aJax.fire();
		cfShowProgressBar();			
	 }
	 
	 function fn_ajaxRequestCallback(json, instance, node, dom){
		cfHideProgressBar();
		
		var nodes = json.$nodes[0];
		var str = "";
		var eduDate = "";
		if(nodes != null){
			for (var inx=0; inx < nodes.length; inx++) {
				eduDate = json.eduDate[inx].$text;
				try{
					eduDate = eduDate.substring(0,4)+"-"+eduDate.substring(4,6)+"-"+eduDate.substring(6,8)
				}catch(e){}
				
				str += "<tr>"
					+ " <td align='center'>"+(inx+1)+"</td>"
					+ " <td>"+json.moduleName[inx].$text+"</td>"
				    + " <td align='center'>"+json.scheduleInstUserName[inx].$text+"</td>"
				    + " <td align='center'>"+eduDate+"</td>"
				    + " <td align='center'>"
				    +    json.scheduleStartHours[inx].$text+":"+json.scheduleStartMinutes[inx].$text 
				    +    " ~ "
				    +    json.scheduleEndHours[inx].$text+":"+json.scheduleEndMinutes[inx].$text 
				    + " </td>"
				    + "</tr>"
			}	    
		}
		
		$("#ajaxList").append(str)
	 }
	 
	 function fn_ajaxRequestErrorCallback(){
		cfHideProgressBar();
		alert("<cmn:tran lbl='오류가 발생했습니다.'/>");
	 }
	 
----------------------단순 ajax cmd----------------------------------------	 
    data.setInt("userSeq", UserSession.getCurrentUserSession().getUserSeq());
	
	LXsync ajax = new LXsync();
	LMultiData rtnData = biz.execLGCProc(data, mdata);
	LSyncMultiData syncMultiData = new LSyncMultiData(rtnData);
	syncMultiData.setOnAfterAction(data.getString("fncName") + "Callback");
	ajax.add(syncMultiData);
    ajax.fire();
				
----------------------단순 ajax Biz----------------------------------------				
public LMultiData execLGCProc(LData data, LMultiData mData) throws LBizException {
	LLog.debug.println("SerCommBiz execLGCProc================>\n" + mData);
	
	LAbstractTransactionManager manager = null;
	String crud = null;
	
	LMultiData rtnMData =  new LMultiData();	
	LData pData = null;
	
	try {
		
		manager = LTransactionManagerFactory.createTransactionManager("jdbc");
		manager.begin();
		
		LCommonDao dao = new LCommonDao();
		
		for(int i=0; i<mData.getDataCount(); i++){
			pData = mData.getLData(i);
			
			crud =pData.getString("crud");
			
			pData.setString("userSeq", data.getString("userSeq"));
			pData.setString("langCode", data.getString("langCode"));
			pData.setString("langCd", data.getString("langCd"));
			pData.setString("siteCode", data.getString("siteCode"));
			pData.setString("siteCd", data.getString("siteCd"));
			pData.setString("cpage", data.getString("cpage"));
			pData.setInt("userId", data.getInt("userId") );
			
			LLog.debug.println(this.getClass() + " pData=\n"+ pData);
			
			if( "R".equals(crud) ){
				rtnMData = (LMultiData)dao.executeQueryProcedure(data.getString("rQueryName"), pData).get(LDaoConstants.SINGLE_RESULTSET);;
				
			}else if( "C".equals(crud) ){
				pData.put("regUserSeq", data.getString("regUserSeq") );
				dao.executeProcedure(data.getString("iQueryName"), pData);
			
			}else if( "U".equals(crud) ){
				pData.put("regUserSeq", data.getString("regUserSeq") );
				dao.executeProcedure(data.getString("uQueryName"), pData);
			
			}else if( "D".equals(crud) ){
				pData.put("regUserSeq", data.getString("regUserSeq") );
				dao.executeProcedure(data.getString("dQueryName"), pData);
			}
		}
		
		manager.commit();

	} catch (Exception e) {
		if (manager != null) {
			try {
				manager.rollback();
				manager.release();
			} catch (DevonException de) {
				throw new LBizException("ROLLBACK FAIL", de);
			}
		}
		LLog.err.write(this.getClass().getName() + "." + "execLGCProc()" + "=>" + e.getMessage());
		throw new LBizException(Constants.MSG_ERROR_CREATE, e);

	} finally {
		if (manager != null) {
			manager.release();
		}
	}

	return rtnMData;
} 


----------------------단순 ajax sql----------------------------------------	
  <!-- 과정 등록/수정 Category1 코드 가져오기-->
  <statement name="RetrieveCourseCateCode1List">
  <![CDATA[
    EXEC  [inno].[SLP_COS0101_COURSE_CATEGORY_1ST_CODE_SEL]	${siteCode}, ${langCd}
   ]]>
  </statement>

-------------------------설정-----------------------------------------	
LConfiguration lconfiguration = LConfiguration.getInstance();
String mode = lconfiguration.get("/devon/framework/serverType/mode");
String uploadUrl  = "http://"+lconfiguration.get("/devon/framework/serverType/server<"+mode+">/ip")+"/user_img";
		
--------------------------devonRefresh---
http://localhost:8080/base/base/devonRefresh.dev
<action name="devonRefresh">
	 <return>/WEB-INF/jsp/admin/resourceRefresh.jsp</return>
</action>

LConfiguration.getInstance().refresh(); //설정,네비
LQueryRefresher.getInstance().refreshAll(); //sql
LangTransChe.getInstance().refresh(); // 다국어
NavigationMenuLoader.loadMenuByAuthogroupId(); // 메뉴

-----------------------------------------------------------------------------
--------------------------엑셀다운로드 jsp
function fncAllExcelDownload() {
	
	var f = document.getElementById("srchForm");
	
	f.columns.value = "▦siteName"
					+ "▦year"
						  ;

	f.columnsText.value = "▦<cmn:tran lbl="사이트" />"
						+ "▦<cmn:tran lbl="이행년도" />"
								   ;
						
						
	f.excelName.value = encodeURI("학점대상자.xls");
	f.action = "<c:url value="/cop/ser/CrudSerCommAjaxCmd.ajax"/>";
	f.target = "_self";
	f.submit();
	
	//cfShowProgressBar();
	
}
--------------------------엑셀다운로드 cms	
	LLog.debug.println("LGC_AJAX_XLS_DWN===============엑셀 다운로드 시작======================>\n" + mdata);
	data.isNullToInitialize();

	// EXCEL 다운로드 처리
	HttpServletResponse res = LActionContext.getHttpServletResponse();
	HttpServletRequest req = LActionContext.getHttpServletRequest();
	res.addHeader("Set-Cookie", "fileDownload=true; path=/");

	String gbn = "▦";
	LMultiData xList = biz.retrieveMultiData(data); // 조회결과
	LMultiData xlsList = new LMultiData(); // excel output Data

	// 타이틀
	LData headerData = new LData();
	String[] columns = data.getString("columns").split(gbn);
	String[] columnsText = data.getString("columnsText").split(gbn);

	if (columns.length > 1) {
		for (int i = 1; i < columns.length; i++) {
			if (xList.containsKey(columns[i])) {
				headerData.setString(columns[i], columnsText[i]);
				xlsList.put(columns[i], xList.get(columns[i]));
			}
		}
	}
	LLog.debug.println("===============엑셀 헤더=======================>\n" + headerData); 
	LLog.debug.println("===============엑셀 data=======================>\n" + xlsList); 
	File file = ExcelUtil.writeLMultiDataToExcelFile(StringUtils.defaultString(data.getString("sheetName"), "Sheet")
			,headerData
			,xlsList);
	this.writeFile(req, res, file, StringUtils.defaultString(data.getString("excelName")));     

	LLog.debug.println("LGC_AJAX_XLS_DWN===============엑셀 다운로드 종료======================>");	




--------------------------엑셀 텝플릿 다운로드 jsp
   	function fncTemplateDownload() {
        var f = document.getElementById("tempForm");
        
		f.templetText.value = "▦<cmn:tran lbl="사번 혹은 이메일(employee no. or e-mail)" />"
		                    + "▦SITE CODE(<cmn:tran lbl="참조" />:reference sheet)"
		                    ;
        
		f.referenceHeader.value = "▦SITE CODE▦<cmn:tran lbl="사이트" />";
        
		f.referenceText.value = "▤001▦LGCHEM KOREA"
                              + "▤002▦LGCHEM Overseas"
		                      ;
		
        f.action = "<c:url value="/cop/ser/CrudSerCommAjaxCmd.ajax"/>";
        f.target = "_self";
        f.submit();
	}
	


--------------------------엑셀 텝플릿 다운로드 cms	
	LLog.debug.println("LGC_AJAX_XLS_TMPL_DWN=====================================>\n" + mdata); 
	
	// EXCEL 템플릿 처리
	data.isNullToInitialize();
	String queryName = data.getString("queryName");
	String rowGbn = "▤";
	String gbn = "▦";
	
	LExcelWriter writer = new LExcelWriter();
	HSSFWorkbook workBook = writer.getWorkbook();

	HSSFFont titleFont = workBook.createFont();
	//titleFont.setFontName("Times New Roman");
	titleFont.setFontName("맑은 고딕");
	titleFont.setFontHeightInPoints((short)10);
	//titleFont.setColor(HSSFColor.WHITE.index);
	titleFont.setBoldweight(HSSFFont.BOLDWEIGHT_BOLD);

	HSSFCellStyle titleStyle = workBook.createCellStyle();
	titleStyle.setFont(titleFont);
	titleStyle.setAlignment(CellStyle.ALIGN_CENTER);
	titleStyle.setVerticalAlignment(CellStyle.VERTICAL_CENTER);
	titleStyle.setBorderBottom(CellStyle.BORDER_THIN);
	titleStyle.setBorderTop(CellStyle.BORDER_THIN);
	titleStyle.setBorderLeft(CellStyle.BORDER_THIN);
	titleStyle.setBorderRight(CellStyle.BORDER_THIN);
	//titleStyle.setFillForegroundColor(HSSFColor.WHITE.index);
	titleStyle.setFillForegroundColor(HSSFColor.YELLOW.index);
	titleStyle.setFillPattern(HSSFCellStyle.SOLID_FOREGROUND);
	titleStyle.setDataFormat(HSSFDataFormat.getBuiltinFormat("text"));
	
	HSSFFont bodyFont = workBook.createFont();
	bodyFont.setFontName("맑은 고딕");
	bodyFont.setFontHeightInPoints((short)10);

	HSSFCellStyle bodyStyle = workBook.createCellStyle();
	bodyStyle.setFont(bodyFont);
	bodyStyle.setAlignment(CellStyle.ALIGN_LEFT);
	bodyStyle.setVerticalAlignment(CellStyle.VERTICAL_CENTER);
	bodyStyle.setBorderBottom(CellStyle.BORDER_THIN);
	bodyStyle.setBorderTop(CellStyle.BORDER_THIN);
	bodyStyle.setBorderLeft(CellStyle.BORDER_THIN);
	bodyStyle.setBorderRight(CellStyle.BORDER_THIN);
	bodyStyle.setDataFormat(HSSFDataFormat.getBuiltinFormat("text"));
   
	writer.setTitleCellStyle(titleStyle);
	writer.setValueCellStyle(bodyStyle);
	
	
	if( queryName == null || "".equals(queryName)){
		
		//템플릿 헤더
/*	                LData headerData = new LData();
		String[] templetText = data.getString("templetText").split(gbn);
		for (int i = 1; i < templetText.length; i++) {
			headerData.setString(templetText[i], "");
		}
*/	                

		LMultiData headerData = new LMultiData();
		String[] templetText = data.getString("templetText").split(gbn);
		for (int i = 1; i < templetText.length; i++) {
			for(int z=0; z<99; z++){
				headerData.add(templetText[i], null);
			}
		}

		
		writer.addSheet(headerData, "Templet");
		
		//Reference 헤더
		String rHeader[] = data.getString("referenceHeader").split(gbn);     
		String rows[]    = data.getString("referenceText").split(rowGbn);
		
		String rText[] = null;
		
		if( rHeader.length > 0) {
			LMultiData m = new LMultiData();

			for(int i = 1; i < rHeader.length; i++) {
				for(int j=1; j<rows.length; j++){
					rText = rows[j].split(gbn);  
					m.add(rHeader[i], rText[i-1]);
				}
			}
			
			writer.addSheet(m, "Reference");
			
		 }    
			
		// 출력
		writer.toStream(data.getString("excelName"));
		
	}


------ie11 개발자도구 다운
https://www.microsoft.com/en-us/download/details.aspx?id=45154

------데이타 픽커
https://jqueryui.com/datepicker/#localization
http://lilymate.tistory.com/486

// 달력
for (var inx=0; inx < nodes.length; inx++) {		
	 $('#viewFromDate_'+inx).datepicker({
		   defaultDate:$('#viewFromDate_'+inx).val()
	   });
	 
	 $('#viewToDate_'+inx).datepicker({
		   defaultDate:$('#viewToDate_'+inx).val()
	   });	
}

----- ...표시
<div style='width:150px;white-space:nowrap; overflow:hidden; text-overflow:ellipsis;'>

----- 스크폴표시
<div class="LblockListTable" style="width:100%;height:390px;overflow-y:scroll;overflow-x:scroll">

------ scrollHeight
document.getElementById("LblockBody").scrollTop = document.getElementById("LblockBody").scrollHeight;
document.body.scrollTop = document.getElementById("LblockBody").scrollHeight;

---- 줄바꿈
function trim(value) {
	value = value.replace(/^\s+/, ""); // 왼쪽 공백 제거
	value = value.replace(/\s+$/g, ""); // 오른쪽 공백 제거
	value = value.replace(/\n/g, "<br>"); // 행바꿈
	value = value.replace(/\r/g, "<br>"); // 엔터 
	return value;
}

----- 테이블 테두리
<table width="500" border="1" cellspacing="0" cellpadding="0" bordercolor="#000000" style="border-collapse:collapse">

------------------------jstl-----------------------------------
<c:if test="${!empty scheduleInfo}">
</c:if>

<c:if test="${data.siteCode == '001'}">
</c:if>
				
<c:forEach begin="0" end="14" varStatus="i">
</c:forEach>
	
<c:forEach items="${schedulehoursList.groupCode}" varStatus="i">
</c:forEach>
	
${fn:replace(qnaDetail.eduStartDate, '-', '.')}
<fmt:formatNumber value="${costTrainList.totalCost[0]}" pattern="##,###.##" /> <cmn:tran lbl='원'/>

<c:choose>
	<c:when test="${classInfo.status[i.index] == '001' || classInfo.status[i.index] == '002}">
			111
	</c:when>
	<c:otherwise>
            22  
	</c:otherwise>
</c:choose> 

------------------------단순팝업링크-----------------------------------
<action name="openException">
<command>lnet.cop.frame.cmd.RetrieveEmptyCmd</command>
<return>/WEB-INF/jsp/lnr/usr/openExecptionPop.jsp</return>
</action>


var url     = "/cop/ser/returnduCreditExclsEmpPop.dev";
var name    = "xlsRtnPop";
var style   = "toolbar=no,status=no,directories=no,scrollbars=yes,location=no,resizable=no,border=0,menubar=no";
var param   = "";
var width   = 500;   //가로 사이즈 조절
var height  = 400;    //세로 사이즈 조절
var xpos    = (screen.availWidth - width  ) / 2;
var ypos    = (screen.availHeight- height ) / 2;
style       = style+',top='+ypos+',left='+ xpos +',width=' + width + ',height=' + height;
url         = url+param;

window.open(url,'xlsRtnPop',style);

-----jQuery 한방 선택-------------------------
-- selectedBox ,부모창 
$("#cateCode1 > option:selected", opener.document).text();

-- ㅡmulti selectedBox 
$("#titleCode option:selected").each(function () {
	titleCode += $(this).val() + ",";
});
 
-- radio
$(":radio[name='chk']:checked").val() 
  
-- checkbox  
$("input[name=chk1]:checkbox:checked").length

--------tr index- 선택-----------------------
	jQuery("#apprListTable span").live("click", function() {
		var tr = jQuery(this).parent().parent();
		var idx = jQuery("#apprListTable tr").index(tr);
	});	
		
-------------------------엔터키
onkeydown="if (event.keyCode	== 13) {fncSearch();	return false;}"

-------------------------정규식 체크
// 정규식 체크
function gf_regularExpression(obj,type){
	var rgExp = "";
	var label = "";
	var val = $(obj).val();
	
	if( val == "" || val == undefined){
		return true;
		
	}else if( type == "INDI_2" ){
		rgExp = /^(-)?\d*(\.)?\d*$/;
		label = "숫자";
		val = val.replace(/,/g, "");

	}else if( type == "INDI_6" ){
		rgExp = /^(19|20)\d{2}$/
		label = "YYYY";
	
	}else if( type == "INDI_7" ){
		rgExp = /^(19|20)\d{2}([.])(0[1-9]|1[012])$/
		label = "YYYY.MM";
	}else{
		return true;
	}

	label = label +" 형식에 맞게 입력하세요.";

	if( !rgExp.test(val) ) {
		alert( label );
		$(obj).focus();
		return false
	}

	return true;
}

-------숫자만 입력하실 수 있습니다
	var rgExp = /^(-)?\d*(\.)?\d*$/;
	
	if( !rgExp.test(  $("#groupCount").val() ) ) {
		alert("<cmn:tran lbl='숫자만 입력하실 수 있습니다'/>.");
		 $("#groupCount").focus();
		return false
	}
		
		

		
-----mssql 페이징
, COUNT(*) OVER() TOTAL_CNT

select * from inno.T_LMS_MEMO
order by memo_seq desc
OFFSET 0 ROWS FETCH NEXT 5 ROWS ONLY;

---------------------------------------
0. 프로시져 내용
select *
 from syscomments c, sysobjects o
 where c.id = o.id
  and o.name = 'SLP_CMM0101_GROUP_CODE_MNG_LIST_SEL'
order by c.id, c.colid

1. MSSQL 테이블/뷰 가져오는 쿼리
SELECT 
    SCHEMA_NAME(SCHEMA_ID) + '.' + A.NAME AS TABLE_NAME,
    CASE WHEN A.TYPE = 'U' THEN 'TABLE' ELSE 'VIEW' END AS TABTYPE,
    ISNULL(B.VALUE,'') AS COMMENTS 
FROM SYS.TABLES A
LEFT JOIN SYS.EXTENDED_PROPERTIES B
ON A.OBJECT_ID = B.MAJOR_ID
AND B.MINOR_ID = 0
AND B.NAME = 'MS_DESCRIPTION'
WHERE A.TYPE IN ('U','V') and a.NAME = '테이블명'
ORDER BY A.NAME ASC
 
2. MSSQL 컬럼 가져오는 쿼리
SELECT
    A.NAME AS TABLE_NAME,
    B.NAME AS COLUMN_NAME,
    UPPER(CONVERT(VARCHAR,TYPE_NAME(B.SYSTEM_TYPE_ID))) +
    CASE
        WHEN UPPER(CONVERT(VARCHAR,TYPE_NAME(B.SYSTEM_TYPE_ID))) = 'INT' THEN ''
        ELSE '(' + CONVERT(VARCHAR,B.MAX_LENGTH) + ')'
    END AS COL_TYPE,
    CASE
        WHEN B.IS_NULLABLE = '0' THEN 'N'
        ELSE 'Y'
    END AS NULLABLE,
    ISNULL(C.VALUE,'') AS COMMENTS
FROM SYS.TABLES A
INNER JOIN SYS.COLUMNS B
ON A.OBJECT_ID = B.OBJECT_ID
AND A.TYPE IN ('U','V')
LEFT JOIN SYS.EXTENDED_PROPERTIES C
ON C.MAJOR_ID = B.OBJECT_ID
AND C.MINOR_ID = B.COLUMN_ID
AND C.NAME = 'MS_DESCRIPTION'
WHERE A.NAME = '테이블명'
AND SCHEMA_NAME(A.SCHEMA_ID) = 'inno'
ORDER BY B.COLUMN_ID ASC

3. MSSQL 테이블 COMMENT 등록/수정
등록 : EXEC sp_addextendedproperty 'MS_Description', '설명', 'user', '계정', 'table', '테이블명'
수정 : EXEC sp_updateextendedproperty 'MS_Description', '설명', 'user', '계정', 'table', '테이블명'
등록 : EXEC sp_addextendedproperty 'MS_Description', '설명', 'user', '계정', 'VIEW', '뷰명'
수정 : EXEC sp_updateextendedproperty 'MS_Description', '설명', 'user', '계정', 'VIEW', '뷰명'

4. MSSQL 컬럼 COMMENT 등록/수정
등록 : EXEC sp_addextendedproperty 'MS_Description', '설명', 'user', '계정', 'table', '테이블명', 'column', '컬럼명'
수정 : EXEC sp_updateextendedproperty 'MS_Description', '설명', 'user', '계정', 'table', '테이블명', 'column', '컬럼명'
등록 : EXEC sp_addextendedproperty 'MS_Description', '설명', 'user', '계정', 'VIEW', '뷰명', 'column', '컬럼명'
수정 : EXEC sp_updateextendedproperty 'MS_Description', '설명', 'user', '계정', 'VIEW', '뷰명', 'column', '컬럼명'


--------테이블 생성 자동 채번-------------------------------------
-- 채번 셋팅
DBCC CHECKIDENT('INNO.T_LMS_APPROVALHIST_MASTER', RESEED, 10000)

-- 현재 채번 확인
DBCC CHECKIDENT('INNO.T_LMS_APPROVALHIST_MASTER', NORESEED)

-- 테이블 생성
  CREATE TABLE inno.T_LMS_MAIL_ELIAN (
       MAIL_SEQ NUMERIC(19,0) identity(1,1) PRIMARY KEY,
       Recipient nvarchar(max) NOT NULL,
       REG_DATE     datetime NOT NULL,
	   REG_USER_SEQ int      NOT NULL
   )
-- 현재 세션에서 채번
SELECT SCOPE_IDENTITY() mail_seq

-- 커서
	DECLARE c_CURSOR CURSOR FOR 
	SELECT ItemValue FROM SLP_SplitIn2Rows(@CC,',')

	OPEN c_CURSOR

	DECLARE @ItemValue NVARCHAR(MAX)

	FETCH NEXT FROM c_CURSOR INTO @ItemValue

	WHILE @@FETCH_STATUS =0
	BEGIN
		SET @cc = @ItemValue
		
		EXEC [inno].[SLP_COMMON_SEND_MAIL_KO]
				   @from_email
				  ,@cc
				  ,NULL
				  ,NULL
				  ,@templetSubject
				  ,@BODY
				  ,1
				  ,1	  
		FETCH NEXT FROM c_CURSOR INTO @ItemValue
	END

	CLOSE c_CURSOR
	DEALLOCATE c_CURSOR
	
---------한줄로 합치기---------------
SELECT DISTINCT
       ID, 
       STUFF((
             SELECT ',' + Title
             FROM    TB_Data b 
             WHERE   b.ID = a.ID
             FOR XML PATH('')
        ),1,1,'') AS NAME 
FROM TB_Data a
	
----------------------------------------------------------
----------------------------------------------------------
----------------------------------------------------------
----------------------------------------------------------
----------------------------------------------------------

import java.io.BufferedReader;
import java.io.FileReader;
import java.util.ArrayList;

public class genCode {

	private static ArrayList<String> column = new ArrayList<String>();
	private static ArrayList<String> name = new ArrayList<String>();
	private static ArrayList<String> comm = new ArrayList<String>();
	private static ArrayList<String> type = new ArrayList<String>();

	private static String gbn = ":";

	public static void main(String[] args) throws Exception {
		String pGbn = "P1"; // <---******P: 프로시져

		BufferedReader br = new BufferedReader(new FileReader("D:/LearningPortal/workspace/nazaro/src/genCode.txt"));

		String[] splits = null;

		if ("P".equals(pGbn)) {
			String str = "";
			String text = "";
			String gbn = "▦";

			while (true) {
				str = br.readLine();
				text += "\n" + str;

				if (str == null)
					break;
			}

			splits = text.split(gbn);
			String inData[] = splits[0].split(",");
			String key[] = splits[1].split(",");
			String sql = splits[2];

			for (int i = 1; i < key.length; i++) {
				sql = sql.replaceAll(key[i].trim(), inData[i].replaceAll("\n", ""));
				System.out.println(key[i].trim() + ":" + inData[i].trim());
			}

			System.out.println(sql);

		} else {

			while (true) {
				String str = br.readLine();
				if (str == null)
					break;

				splits = str.split(gbn);
				column.add(splits[0].trim());
				name.add(CamelUtil.convert2CamelCase(splits[0].trim()));
				// name.add(splits[0].trim());
				comm.add(splits[1].trim());
				type.add(splits[2].trim());
			}

			ajaxGetVal();

			proc();
			insertSql();
			updateSql();
		}

	}

	private static void ajaxGetVal() {
		System.out.println("==============ajaxGetVal=================");
		String field = "";

		System.out.println("jQuery================================");

		for (int i = 0; i < name.size(); i++) {
			field += ", \"" + name.get(i) + "\"";

		}

		System.out.println("columns : [\"chk:CHECKBOX\"" + field + "]");

		System.out.println("\najax list================================");
		field = "";
		int num = 10;
		String var = "";
		// var rowNum ,creditId ,siteCode ,year ,titleCode ,gradDivision ,t
		for (int i = 0; i < name.size(); i++) {

			var += " ," + name.get(i);

			field = "var " + name.get(i) + " = json." + name.get(i) + "[i].$text;";
			System.out.println(field);
		}

		// System.out.println("\n\n\nvar rowNum"+var+";");

		System.out.println("\n");
		System.out.println("var tableToInsert = document.getElementById(\"crdtListTable\");");
		System.out.println("var newTr = tableToInsert.insertRow(rowNum);");

		for (int i = 0; i < name.size(); i++) {
			System.out.println("var oCell" + (num + i) + " = newTr.insertCell(" + i + ");");
		}

		System.out.println("");
		System.out.println("if(i==0){");
		System.out.println("    newTr.className=\"Lfirst\";");
		System.out.println("}");
		System.out.println("if(i % 2 == 0){");
		System.out.println("    newTr.bgColor = \"#EAEBEB\";");
		System.out.println("}");

		System.out.println("");
		for (int i = 0; i < name.size(); i++) {
			System.out.println("oCell" + (num + i) + ".align=\"center\";");
		}

		System.out.println("\n");
		System.out.println("oCell" + num
				+ ".innerHTML = \"<input type='checkbox' name='optn' ><input type='hidden' name='chkVal' value='N' size='1'><input type='hidden' name='creditId' value='\"+creditId+\"' >\";");
		for (int i = 0; i < name.size(); i++) {

			System.out.println("oCell" + (num + i + 1) + ".innerHTML = \"<input type='text' class='Ltext' id='" + name.get(i) + "'  name='" + name.get(i) + "'	value='\"+" + name.get(i)
					+ "+\"' size='4' maxlength='4' disabled>\";");
		}

		System.out.println("\n");
		System.out.println("oCell" + num
				+ ".innerHTML = \"<input type='checkbox' name='optn' ><input type='hidden' name='chkVal' value='N' size='1'><input type='hidden' name='creditId' value='' >\";");
		for (int i = 0; i < name.size(); i++) {

			System.out.println("oCell" + (num + i + 1) + ".innerHTML = \"<input type='text' class='Ltext' id='" + name.get(i) + "'  name='" + name.get(i) + "'	value='' size='4' maxlength='4'>\";");
		}

		System.out.println("\n=================필수 값==================");
		System.out.println("var optn = document.getElementsByName(\"optn\")[i];");
		for (int i = 0; i < name.size(); i++) {
			System.out.println("var " + name.get(i) + " = document.getElementsByName(\"" + name.get(i) + "\")[i]; //" + comm.get(i));
		}

		System.out.println("\n");
		for (int i = 0; i < name.size(); i++) {
			System.out.println("if (!f_checkRequired(" + name.get(i) + ", lavel_msg_" + name.get(i) + ")) {return;} //" + comm.get(i));
		}

		System.out.println("\n");
		for (int i = 0; i < name.size(); i++) {
			System.out.println("\n                //" + comm.get(i));
			System.out.println("                if(!isNumber(" + name.get(i) + ")){\n                    alert(alert_msg_021);\n                    " + name.get(i)
					+ ".focus();\n                    return;\n                }");
		}

		System.out.println("\n");
		for (int i = 0; i < name.size(); i++) {
			System.out.println("var lavel_msg_" + name.get(i) + " = \"<cmn:tran lbl='" + comm.get(i) + "'/>\";");
		}

		System.out.println("\n================ajax addQuery===============");
		System.out.println("aJax.addQuery(\"optn\"		, optn.value);");
		for (int i = 0; i < name.size(); i++) {

			System.out.println("aJax.addQuery(\"" + name.get(i) + "\"		, " + name.get(i) + ".value);");
		}

	}

	private static void cout(String str) {
		System.out.println("==============<c:out=================");
		String field = null;
		for (int i = 0; i < name.size(); i++) {
			field = str + "." + name.get(i);
			field = "<c:out value=\"${" + field + "}\"/>";

			System.out.println(field);
		}
	}

	private static void insertSql() {
		System.out.println("==============insertSql======GETDATE() @userSeq===========");

		String cName = "";
		String vName = "";
		String field = "";

		for (int i = 0; i < name.size(); i++) {

			cName += "          , " + column.get(i) + "\n";
			vName += "          , ${" + name.get(i) + "}\n";

		}

		field = "INSERT INTO inno.XXXX\n" + "          (" + cName.replaceFirst(",", "") + " ) values (" + vName.replaceFirst(",", "") + ")";

		System.out.println(field);
	}

	private static void updateSql() {
		System.out.println("==============updateSql=======GETDATE() @userSeq==========");

		String field = "";

		for (int i = 0; i < name.size(); i++) {
			field += "     , " + column.get(i) + "=${" + name.get(i) + "}\n";

		}
		/*
		 * UPDATE inno.T_LMS_CREDIT_SCHEME SET SITE_CODE = @siteCode, WHERE
		 * CREDIT_ID = @creditId
		 */
		field = "UPDATE inno.XXXX\n" + "   SET " + field.replaceFirst(",", "") + " WHERE ";

		System.out.println(field);
	}

	private static void proc() {
		System.out.println("==============proc======GETDATE() @userSeq===========");

		String proc = "";
		String field = "";

		for (int i = 0; i < name.size(); i++) {
			proc += "${" + name.get(i) + "} ,\n";

			field += "@" + name.get(i) + "                  " + type.get(i) + ",\n";

		}

		System.out.println("EXEC inno.XXXX" + proc + " ${userSeq}");
		System.out.println("====================================================");
		System.out.println(field + "@userSeq int");
	}

	private static void field() {
		System.out.println("==============gridField=================");
		String field = null;
		for (int i = 0; i < name.size(); i++) {

			field = ",{ label: '" + comm.get(i) + "'      ,name: '" + name.get(i) + "'   ,width: 100              ,editType: 'text'}";

			System.out.println(field);
		}
	}

	private static void gridField() {
		System.out.println("==============gridField=================");
		String field = null;
		for (int i = 0; i < name.size(); i++) {

			field = ",{ label: '" + comm.get(i) + "'      ,name: '" + name.get(i) + "'   ,width: 100              ,editType: 'text'}";

			System.out.println(field);
		}
	}

	private static String camal(String str) {
		String[] tmp = str.split(":");
		return "";

	}

	/*
		SITE_CODE : VARCHAR(3) : 사이트 코드
		SITE_CODE1 : VARCHAR(3) : 사이트 코드1
		SITE_CODE2 : VARCHAR(3) : 사이트 코드2
		SITE_CODE3 : VARCHAR(3) : 사이트 코드3
	 */

	/*
	 * 앞에 전부 콤마 붙일것
	 * 
	 * ,'001' ,'' ▦ , @siteCode , @cateCode1 , @cateCode ▦
	 * 
	 * SELECT UCT.CAT_NAME + ' > ' + CT.CAT_NAME CAT_NAME
	 */

}


	 