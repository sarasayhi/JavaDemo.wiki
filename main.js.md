var MaxInputs = 8; //maximum input boxes allowed
var $InputsWrapper = $("#InputsWrapper"); //Input boxes wrapper ID
var $AddButton = $("#AddMoreFileBox"); //Add button ID
var FieldCount = 1; //to keep track of text box added
function pageInit() {
    eventTrigger();
    initDataList();
}
function initDataList() {
    var params = {};
    params['acc'] = "ddd";
    console.log(JSON.stringify(params));
    epm.ajax("list/doc",JSON.stringify(params), function (result) {
        // if (result.ans != 'ok') {
        //     return;
        // }
        console.log(JSON.stringify(result));
        // [
        //     {
        //         "id":1,
        //         "name":"0371e1de-0cce-11e4-985a-32de0f717c8f.jpg",
        //         "content":"",
        //         "tags":"tags",
        //         "collectCnt":0,
        //         "createTime":1513343304000,
        //         "updateTime":1513343304000,
        //         "userId":0,
        //         "deleted":0,
        //         "ext":null
        //     },
        //     {
        //         "id":2,
        //         "name":"files",
        //         "content":"",
        //         "tags":"tags",
        //         "collectCnt":0,
        //         "createTime":1513449917000,
        //         "updateTime":1513449917000,
        //         "userId":0,
        //         "deleted":0,
        //         "ext":"files"
        //     }
        // ]
        var $dataList = $('#dataList'),
            // $load = $('.load-text'),
            // $dataItem = $('.cm-label-item'),
            html = '';


        // if (epm.isEmpty(result['data'][0]) && epm.isEmpty(epm.getUrlParam('sid'))) {
        //     if ($dataItem.length == 0) {
        //         $('.cm-empty').fadeIn(100).slideDown(200).prev().hide();
        //     } else {
        //         $load.show().removeClass('load').text('没有数据了,亲');
        //     }
        // } else if ((epm.isEmpty(result['data'][0]) && !epm.isEmpty(epm.getUrlParam('sid'))) || result.data['length'] < params['rows']) {
        //     $load.show().removeClass('load').text('没有数据了,亲');
        // } else {
        //     $load.show().addClass('load').text('加载更多');
        // }
        var path = "";
        $.each(result, function(index, value) {
            //
            //     if (index == rows - 1) {
            //         return;
            //     }
            // for (var i = 0; i < 5; i++) {
            if(index == 0){
                path = value['tags'];
            }
            html += '<li class="">'
                + '<div class="detail-list-title">'
                + '<div title="' + value["id"] + '">' + value["id"] + '</div>'
                + '<div title="' + value["name"] + '">' + value["name"] + '</div>'
                + '<div title="' + value["name"] + '">' + value["name"] + '</div>'
                + '<div>' + epm.getDateTime(value["createTime"]) + '</div>'
                + '<div>' + value["tags"] + '</div>'
                + '<div>'
                + '<a class="cm-btn-sm cm-btn-active">详情</a>'
                + '<a href="'+ path + value["name"] + '" class="cm-btn-sm cm-btn-active download" data-name="' + value["name"] + '">下载</a>'
                + '<a class="cm-btn-sm cm-btn-active">编辑</a>'
                + '<a class="cm-btn-sm cm-btn-active">删除</a>'
                + '</div>'
                + '</div></li>';
            // }
        });
        $dataList.append(html);

        $('a.download').on({
            click:function () {
                var fileName = $(this).attr('data-name');
                console.log(fileName);
                epm.ajax("/download",fileName, function (result) {
                    console.log("yest download");
                });

            }
        });
    });

// }
// )
// ;
}

function eventTrigger() {
    //on add input button click
    $AddButton.click(function (e) {
        var x = $InputsWrapper.find('li').length; //initlal text box count
        // var x = $InputsWrapper.find('input[type="file"]').length; //initlal text box count
        if (x <= MaxInputs) //max input box allowed
        {
            FieldCount++; //text box added increment
            //add input box
            $InputsWrapper.append('<li class="detail-list-title">'
                +'<div><a class="cm-btn-sm cm-btn-active removeclass">删除</a></div>'
                // +'<div>'+FieldCount+'</div>'
                +'<div><input type="file" name="file" id="field_' + FieldCount + '"/></div>'
                // +'<div><input type="text" name="tags" id="tag_' + FieldCount + '"/></div>'
                +'<span id="result"></span>'
                +'</li>');
            x++; //text box increment
        }
        return false;
    });

    $("body").on("click", ".removeclass", function (e) { //user click on remove text
        var x = $InputsWrapper.find('li').length;
        // var x = $InputsWrapper.find('input[type="file"]').length;
        if (x > 1) {
            $(this).parents('li').remove(); //remove text box
            x--; //decrement textbox
        }
        return false;
    });

    $("#btnSubmit").click(function (event) {

        //stop submit the form, we will post it manually.
        event.preventDefault();

        fire_ajax_submit();

    });
}
function fire_ajax_submit() {

    // Get form
    var form = $('#fileUploadForm')[0];

    var data = new FormData(form);
    // var data = new FormData();
    // var params = {};
    // data.append('files', $('input[type=file]')[0].files[0]);
    // data.append('tags', $('input[type=file]')[0].files[0]);
    // data.append("CustomField", "This is some extra data, testing");

   /* $('#InputsWrapper').find('li').each(function (key,value) {
        params[key]["file"] = $(this).find('input[type=file]').files;
        params[key]["tags"] = $(this).find('input[name=tags]').val();
    });*/
    $("#btnSubmit").prop("disabled", true);

   /* epm.ajax("api/upload/multi",JSON.stringify(params), function (result) {
        $("#result").text(result);
        console.log("SUCCESS : ", result);
        $("#btnSubmit").prop("disabled", false);
    });*/

    // var request = new XMLHttpRequest();
    // request.open("POST", "submitform.php");
    // formData.append("serialnumber", serialNumber++);
    // request.send(data);
    $.ajax({
        type: "POST",
        enctype: 'multipart/form-data',
        url: "api/upload/multi",
        data: data,
        //http://api.jquery.com/jQuery.ajax/
        //http://developer.mozilla.org/en-US/docs/Web/API/FormData/Using_FormData_Objects
        processData: false, //prevent jQuery from automatically transforming the data into a query string
        contentType: false,
        cache: false,
        timeout: 600000,
        success: function (data) {

            $("#result").text(data);
            console.log("SUCCESS : ", data);
            $("#btnSubmit").prop("disabled", false);

        },
        error: function (e) {

            $("#result").text(e.responseText);
            console.log("ERROR : ", e);
            $("#btnSubmit").prop("disabled", false);

        }
    });

}