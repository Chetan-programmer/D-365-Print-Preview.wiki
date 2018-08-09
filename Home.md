Welcome to the D-365-Print-Preview wiki!

1. Customized the Opportunity Payout for the purpose of Print. 
2. Get the formId, In the URL of the form where you get the FormID (GUID).
3. Get the Current Opportunity record Guid.
4. Create New webResource type should be javascript & Pest the Javascript method "PrintPreview()"  mention below.
5. Customize ribben bar add the new button & configure the button command where you call the web resource name. 


Javascript Code
function PrintPreview() {
//formid should be change 
window.open(Xrm.Page.context.getClientUrl() + "/_forms/print/print.aspx?allsubgridspages=false&formid=8DC802CF-A8A1-463D-8EBD-2F64DBAAA8FB" + "&id=" + Xrm.Page.data.entity.getId() +
"&objectType=" + Xrm.Page.context.getQueryStringParameters().etc);
}

