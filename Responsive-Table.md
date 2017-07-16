replaced this:
 <pre>
var json = "<h4>Ajax Response</h4><pre>"`
                `+ JSON.stringify(data, null, 4) + "</pre>";`
            `$('#feedback').html(json);
</pre>

with this:
<pre>var trHTML = '';`

            `$.each(data, function (i, item) {`

                `trHTML += '<tr>'+`
                    `'<td>' + data[i].id + '</td><td>' + data[i].shop + '</td>'+`
                    `'<td>' + data[i].cake + '</td><td>' + data[i].quantity + '</td>'+`
                    `'<td>' + data[i].message + '</td><td>' + data[i].created + '</td>'+`
                    `'<td>' + data[i].due + '</td><td>' + data[i].status + '</td>'+`
                    `+'</tr>';`
            `});`

            `$('#cakeTable').html(trHTML);
</pre>

references:
https://www.sitepoint.com/community/t/how-to-properly-populate-html-table-with-jquery-ajax-using-json-formatted-data/202187
