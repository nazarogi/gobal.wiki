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


	 