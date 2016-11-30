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
		
		

		
		
