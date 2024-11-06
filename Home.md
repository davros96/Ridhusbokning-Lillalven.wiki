Welcome to the Ridhusbokning-Lillalven wiki!
This page is a constant work in progress




This page aims to facilitate finding information about BRs created by consultants in other projects. It is not complete, and everyone are encouraged to make contributions.

Main repository for API based BRs: https://bitbucket.medius-group.com/projects/CBBR/repos/apibasedbusinessrules/browse (you have to be on the Medius VPN to access it).

General note of warning: Incorrectly written API rule can break not just tenants but entire clouds by excessive use of CPU resources for example. With sufficient number of invoices even simple API rules can degrade performance and implementing API rules should only be done if you understand the underlying processes that are affected and have some programming experience so that you know in detail what the code you are implementing is working. 


Commonly used
Change item number and description to match the extra charge fields’s display name in Capture
Set the Pre-approval field based on the email sender address
Scan project number (or other dimension) and create coding line from scanned value
Get Supplier From Order Number On Invoice
Pre Accounting With Default Dim1 And Dim3
FIK-code (Denmark) (mainly used in connection with M3)
FIK-code (Denmark) (For D365FO/AX)
Simple FIK Validation
Move taxes to line level
Add Label based on...
...Supplier Name
...Combination of taxes on Invoice and currency on Supplier
...Custom field on Invoice
...Custom field on Supplier
...Custom Field on Purchase Order
...Combination of Custom Field on Invoice & Supplier
...Combination of Custom Field on Invoice & Company
...Payment terms on the Supplier
Utility Vendors - Set Invoice # for vendors marked as Utilty vendors to Scanned Value + Invoice Date
Modify Order Number
Set custom field on Invoice Head
Update Invoice with Payment Information
Less commonly used
Copy custom field to coding dimension on an Expense invoice
Set Due Date
Set due date from cash discount
Validate Item #
Remove coding lines
Manipulate Invoice Lines
Remove special characters from the Invoice Number
Move Line Description to Head
Change the OriginalDocumentType for Payment/Check Requests to Expense
Remove $0 lines
Clean up Invoice Number
MakeInvoiceNumberUpperCase
GroupInformationBasedOnInvoiceLine
Contract based invoice - Copy line description of the first coding line to all lines
IntegrationMessage - Add supplier name to Ftx1 on Invoice.CustomField_Text1 and coding.customfield_text1 (AX best practice)
EDIDocumentImportLookup - Sets invoice number length to right most 10 positions
IntegrationMessageImportPerspective - Rule imports custom fields from response messages
EDIDocumentImportLookup - Sets Due Date to the Invoice Date for Credit Notes
EDIDocumentImportLookup - Rule copies invoice date to invoice.CustomField_DateTime1 for Polish Tax Date field
Add tax deviation to line with biggest taxamount.
Reclassifying an Invoice
Set Coding Line Description (.FreeText1) to MediusFlow Procurement Order Item Description
Set Coding Line Dimension Value to Dimension External System Id
Recalculate line amounts from incl. VAT to excl. VAT.
Validating of the KreditorNumber number in FIK nummber 
Add label based on VAT_REGISTRATION_NUMBER OR supplier currency = GBP + invoice date <1/1/2021 (for Brexit check on UK vendors)
Change item number & description on lines with zero amount
Change all line amounts to negative on PO invoices if credit note
EDIDocumentImportLookup - Find order number based on item number
Finnish payment reference (Viite) check
Split header TAX tolerance fix for Scanned TAX amount
Split discount amount on header and apply discount proportionally to invoice lines, except freight and rounding
Add Date to Account for designated suppliers
Find profit center on PO Line custom field and add to corresponding freight coding lines on Dimension4
As implemented at KIK
Translate field value using lookup table
PO Header Discount Coding fix, Ax2009.
Remove Posting line with 0 quantity on GR-line.
Locate PO using any Order Identifier
Search pattern in field and copy value to Order Identifier
Remove lines on credit PO-invoices
Update Tax Indicator 1 to VAT Code entered on Invoice
Commonly used
This section lists relatively typical enhancements.

 

Change item number and description to match the extra charge fields’s display name in Capture


#Author: Chelsea Prince
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Correct Exception Type Names from capture
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System.Text.RegularExpressions
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
for line in invoice.Lines:
  #if line.ItemNumber == 'FreightCost':
    #line.ItemNumber = line.ItemNumber.Substring (0,3)
      #line.ItemNumber = String.Concat(line.ItemNumber, firstThree)
    #line.ItemNumber = 'Allowance Discount'
    #line.ItemDescription = 'Allowance Discount'
  if line.ItemNumber == 'PackagingCost':
    #line.ItemNumber = line.ItemNumber.Substring (0,9)
    line.ItemNumber = 'Surcharge'
    line.ItemDescription = 'Surcharge'
  elif line.ItemNumber == 'EnvironmentalCost':
    #line.ItemNumber = line.ItemNumber.Substring (0,9)
    line.ItemNumber = 'Tariff charge'
    line.ItemDescription = 'Tariff charge'
  elif line.ItemNumber == 'AdditionalCost':
    #line.ItemNumber = line.ItemNumber.Substring (0,9)
    line.ItemNumber = 'Fuel surcharge'
    line.ItemDescription = 'Fuel surcharge'
Set the Pre-approval field based on the email sender address
As implemented at Mcmenamins


#Author: Chelsea Prince
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: This rule will copy the email subject to the reference field for routing purposes
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
for identifier in invoice.SupplierIdentifiers:
  supplier = api.GetSuppliersByIdentifierWithoutType(identifier.IdentifierValue).FirstOrDefault();
  if supplier != null:
    break
if supplier != null:
    invoice.PreApprovedReference = invoice.EmailSenderAddress
    metaApi.AddHistoryEntry("Pre-approval", "Email sender address copied to the pre-approval reference field")
 

Scan project number (or other dimension) and create coding line from scanned value
This rule will fetch the reference and if it's a valid dimension 1 value precode it

As implemented at Sioux


#Author:GG
#Perspective: EdiDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: This rule will fetch the reference and if it's a valid dimension 1 value precode it
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
#Check if the invoice object is null
if invoice is null:
  return
#Check if invoice is Expense invoice
if(invoice.InvoiceType != "Medius.ExpenseInvoice.Entities.ExpenseInvoice"):
  return
#Stop if nothing is scanned
if string.IsNullOrEmpty(invoice.CustomField_Text5):
  return
api = GetAPI[of MasterDataBusinessRuleAPI]()
apiMetaData = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
invoice.CodingLines.Clear()
if not invoice.Lines.Any():
  lineToAdd = Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoiceLine()
  lineToAdd.Quantity = 1
  lineToAdd.Amount = invoice.Gross - invoice.Tax
  lineToAdd.UnitPrice = lineToAdd.Amount
  invoice.Lines.Add(lineToAdd)
if (System.String.IsNullOrEmpty(invoice.CustomField_Text5)):
  codinglinenumber = 1
  for line in invoice.Lines:
    codingLine = invoice.AddNewCodingLine()
    codingLine.LineNumber = codinglinenumber
    codinglinenumber++
  return
#Create a coding line if project number has been selected
if (not System.String.IsNullOrEmpty(CustomField_Text5)):
  invoice.CustomField_Text5 = invoice.CustomField_Text5.ToUpper() #Change 2018-12-04
  projectNumber = "P."+invoice.CustomField_Text5
  api = GetAPI[of MasterDataBusinessRuleAPI]()
  dim1lookup = api.GetDimensionValue(projectNumber, "Dimension1")
  if dim1lookup is null:
    codinglinenumber = 1
    for line in invoice.Lines:
      codingLine = invoice.AddNewCodingLine()
      codingLine.LineNumber = codinglinenumber
      codinglinenumber++
    #codingLine.Dimensions.FreeText5 = "AUTO"
    return
  codinglinenumber = 1
  for line in invoice.Lines:
    codingLine = invoice.AddNewCodingLine()
    codingLine.Dimensions.Dimension1 = projectNumber
    codingLine.LineNumber = codinglinenumber
    codinglinenumber++
 

Get Supplier From Order Number On Invoice
Gets supplier from order number on the invoice to avoid the invoice getting stuck in document import when identifier matches multiple suppliers

When using Capture remember that there only will be the unique identifier sent to APA and thus you will always only get a single result in the lookup. So if using Capture it is up to the user to get the supplier correct. 

As implemented at Jula


#Name: GetSupplierFromOrderNumberOnInvoice
#Author: Prasit Sengupta
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: Gets supplier from order number on the invoice to avoid the invoice getting stuck in document import when identifier matches multiple suppliers
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
if(invoice.InvoiceType == "Medius.OrderbasedInvoice.Entities.OrderbasedInvoice"):
  orderSupplierExternalSystemId = ''
  orderSupplierId = ''
  api = GetAPI[of MasterDataBusinessRuleAPI]()
  for identifier in invoice.SupplierIdentifiers:
    for supplier in api.GetSuppliersByIdentifier(identifier.IdentifierType, identifier.IdentifierValue):
      order = api.GetPurchaseOrder(invoice.OrderIdentifier, supplier.SupplierId)
      if (order != null):
        orderSupplierExternalSystemId = supplier.ExternalSystemId
        orderSupplierId = supplier.SupplierId
        break;
      if (orderSupplierExternalSystemId != ''):
        break;
    if (orderSupplierExternalSystemId != ''):
      #metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
      #metaApi.AddComment(orderSupplierExternalSystemId)
      #metaApi.AddComment(orderSupplierId)
      invoice.SupplierIdentifiers.Clear();
      newIdentifier_1 = Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierIdentifier()
      newIdentifier_1.IdentifierType = "EXTERNAL_SYSTEM_ID"
      newIdentifier_1.IdentifierValue = orderSupplierExternalSystemId
      invoice.SupplierIdentifiers.Add (newIdentifier_1)
      newIdentifier_2 = Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierIdentifier()
      newIdentifier_2.IdentifierType = "FINANCIAL_SYSTEM"
      newIdentifier_2.IdentifierValue = orderSupplierId
      invoice.SupplierIdentifiers.Add (newIdentifier_2)
      break;
Pre Accounting With Default Dim1 And Dim3
This rule will fetch a custom field value from the Supplier and apply it on the coding of the invoice

As implemented at Coop Väst


#Author: Prasit Sengupta
#Perspective: EdiDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: This rule will fetch a custom field value from the Supplier and apply it on the coding of the invoice 
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
for identifier in invoice.SupplierIdentifiers:
  supplier = api.GetSuppliersByIdentifierWithoutType(identifier.IdentifierValue).FirstOrDefault();
  if supplier != null:
    break
if supplier != null:
  costAccount = supplier.CustomField_Text1 
  supplierCategory = supplier.CustomField_Text2
  setInvoiceReferenceAsCostCenter = supplier.CustomField_Text3
  if string.IsNullOrEmpty(setInvoiceReferenceAsCostCenter):
    costCenter = null
  else:
    costCenter = invoice.Reference
  if string.IsNullOrEmpty(costAccount) and string.IsNullOrEmpty(supplierCategory) and string.IsNullOrEmpty(costCenter):
    return
  if costAccount.StartsWith('5') or costAccount.StartsWith('6') or costAccount.StartsWith('7') or costAccount.StartsWith('8'):
    dim2Lookup = api.GetDimensionValue(costCenter, "Dimension2")
    if dim2Lookup != null:
      newCostAccount = dim2Lookup.CustomField_Text1
      if not String.IsNullOrEmpty(newCostAccount):
        dim1Lookup = api.GetDimensionValue(newCostAccount, "Dimension1")
        if dim1Lookup != null:
          costAccount = newCostAccount
  invoice.CodingLines.Clear()
  invoice.Lines.Clear()
  net = invoice.Gross - invoice.Tax
  if (invoice.Net != null):
    net = invoice.Net
  line = Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoiceLine()
  line.Quantity = 1
  line.Amount = net
  line.UnitPrice = net
  line.ItemNumber = "AUTO"
  invoice.Lines.Add(line)
  codingLine = invoice.AddNewCodingLine()
  codingLine.Dimensions.Dimension1 = costAccount
  codingLine.Dimensions.Dimension2 = costCenter
  codingLine.Dimensions.Dimension3 = supplierCategory
  codingLine.LineNumber = 1
  if (not string.IsNullOrEmpty(supplierCategory)):
    api_MetaData = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
    api_MetaData.AddLabel("Varufaktura")
FIK-code (Denmark) (mainly used in connection with M3)
Position-based handling of FIK in order to work with Infor M3

As implemented at Hilding Anders


#Original author: Johan Hedlund, based on the KID-validator by Emil W
#Modified by: Magnus Jonasson
#Modified by: Niclas Stamfjord 170308, make is possible to invalidate and edit an invoice with FIK number
#Modified by: Mikael Ivarsson 171113 Character independant validation
#Modification: Position-based handling of FIK in order to work with Infor M3
#Perspective: EdiDocumentImportLookUpPerspective
#Operates on: EdiSupplierInvoice
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
#Get the api
api = GetAPI[of MasterDataBusinessRuleAPI]()
companyID = api.CurrentCompany.CompanyId
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
if invoice.CustomField_Boolean5 == true:
return
if not (System.String.IsNullOrEmpty(invoice.PaymentReference)):
inputValue = invoice.PaymentReference.Replace(" ", "")
#inputValue = invoice.CustomField_Text2
#check if FIK-field is empty
blnEmpty = false
#invoice.CustomField_Text3 = inputValue
#M3 You can add check on companyID in the IF-statement below, unless you add the businessrule on a specific company and not on ROOT company
if(System.String.IsNullOrEmpty(inputValue)):
blnEmpty = true
#check if FIK-field contains required characters
if(not blnEmpty):
inputValue = inputValue.Trim()
requiredCharCheck = false
inputValue = inputValue.Replace(" ","")
inputValue = inputValue.Replace("<", "|")
inputValue = inputValue.Replace(">", "|")
inputValue = inputValue.Replace("+", "|")
#Last char might be | or blank 
if inputValue.Length - inputValue.IndexOf("|",inputValue.Length-1) == 1:
inputValue = inputValue.Substring(0,inputValue.Length-1) 
a = inputValue.Length
b = inputValue.IndexOf("|",0)
c = inputValue.IndexOf("|",b+1)
d = inputValue.IndexOf("|",c+1)
if(b == 0 and (c + 1) == 4 and (d - (c+1)) == 15 and ((a) - (d+1)) == 8):
requiredCharCheck = true
#if required characters are present, divide the code into its three subfields and validate fields
if(not blnEmpty and requiredCharCheck):
inputValueSplit = inputValue.Substring(0, inputValue.Length)
e = inputValueSplit.IndexOf("|", 1)
f = inputValueSplit.IndexOf("|", e+1)
cardType = inputValueSplit.Substring(1, e-1)
paymentRef = inputValueSplit.Substring(e+1, f-e-1)
creditorRef = inputValueSplit.Substring(f+1, inputValueSplit.Length-(f+1))
controlDigit = System.Convert.ToInt16(paymentRef.Last().ToString())
stringWithoutCheckDigit = paymentRef.Substring(0, paymentRef.Length-1)
multiplier = 1
#check length of creditor reference 
creditorRefOk = false 
if(creditorRef.Length == 8):
creditorRefOk = true
#check length of payment reference
paymentRefOk = false 
if(paymentRef.Length == 15):
paymentRefOk = true
#calculate and compare control digit
isModCalcOk = false
sumCalc = 0
if(requiredCharCheck == true and creditorRefOk == true and paymentRefOk == true):
sumCalc = 0
pos = 2
multiplier = 1
for item in stringWithoutCheckDigit.Reverse():
value = System.Convert.ToInt16(item.ToString())
toAdd = (value*pos)/10 + (value*pos) % 10
sumCalc = sumCalc + toAdd
pos = pos - multiplier
multiplier = -multiplier
modRes = 10 - (sumCalc % 10)
#Temporary fix for checkDigit calc
if(modRes == 10):
modRes = 0
if(modRes == controlDigit):
isModCalcOk = true
#AddError(string.Format("The FIK number {0} is valid, Control digit is {1}", inputValue, controlDigit) + "FIK-parts are:" + cardType + " " + paymentRef +" "+ creditorRef)
#AddError("Mod 10 is ok")
#M3 wants cardtype + payment reference padded with blank spaces at the end up to 20 characters, before creditor number. FIK-code ends up in APS200
resultStr1 = (cardType + paymentRef)
resultStr2 = resultStr1.PadRight(20)
resultStr = (resultStr2 + creditorRef)
invoice.PaymentReference = resultStr
if(isModCalcOk == false):
AddError(string.Format("The FIK number {0} is not valid, Control digit is {1} but expected value is {2}.", inputValue, controlDigit, modRes))
#else:
if(not blnEmpty and (not requiredCharCheck or not creditorRefOk or not paymentRefOk)):
AddError(string.Format("The FIK number {0} is missing characters (+ or <), or the number of digits in the payment- or creditor-reference values are incorrect. They must be 15 and 8 digits. ", inputValue ))
invoice.CustomField_Boolean5 = true
FIK-code (Denmark) (For D365FO/AX)
FIK for D365FO/AX


#Author = Dan Göransson
#Description: Washes FIK-number to work with Dynamics.
#Objecttype=Medius.Integrations.IntegrationDocument
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
api = GetAPI[of MasterDataBusinessRuleAPI]() 
invoice = IntegrationDocument as Medius.PurchaseToPay.Integrations.IntegrationSupplierInvoice
if not (System.String.IsNullOrEmpty(invoice.PaymentReference)):
  inputValue = invoice.PaymentReference
  l = inputValue.Length
  if (l > 24 and l <= 31) and (inputValue.IndexOf("+",0) > 0 or inputValue.IndexOf('<',0)>0):
    startValue = inputValue.Substring(0,5)
    startValue = startValue.Replace(">","+")
    bl1 = startValue.IndexOf(" ")
    bl2 = startValue.LastIndexOf(" ")
    if (bl1>0 and bl2>bl1):
      startValue = startValue.Substring(0,bl2).Replace(" ","") + "<"
      inputValue = startValue + inputValue.Substring(5,l-5)
    a = inputValue.IndexOf("<")
    if (a > 5 or a < 0):
      a = inputValue.IndexOf(">",0)
      inputValue = inputValue.Replace(">","")
      if (a < 6 and a >=0):
        a=a+1
      if (a > 5 or a < 0):
        a=0
    b = inputValue.IndexOf("+",a+1)
    if b <= 0:
      b = inputValue.IndexOf(" ",15)
    if b > 0:
      outputValue = inputValue.Substring(a+1,(b-1)-a)
      invoice.PaymentReference = outputValue.Replace(" ","")
Simple FIK Validation


As implemented at Ahlsell


#Common FIK validation
#Author Mikael Ivarsson
#Perspective: EdiDocumentImportLookUpPerspective
#Operates on: EdiSupplierInvoice
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
#Get the api
api = GetAPI[of MasterDataBusinessRuleAPI]()
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
#If already validated: return
if invoice.CustomField_Boolean5 == true:
  return
if not (System.String.IsNullOrEmpty(invoice.PaymentReference)):
  inputValue = invoice.PaymentReference.Replace(" ", "")
#check if FIK-field is empty
blnEmpty = false
if(System.String.IsNullOrEmpty(inputValue)):
  blnEmpty = true
if(not blnEmpty):
  inputValue = inputValue.Trim()
  cleanFIK = System.Text.RegularExpressions.Regex.Replace(inputValue,"[^0-9]","")
  #Two first digits is the CardType
  cardtype = cleanFIK[:2]
  #Last eight digits is the suppliercode
  supplier = cleanFIK[-8:cleanFIK.Length]
  #Actual payment reference is either 15 or 16 digits long
  payref = cleanFIK[2:-8]
  #Valid vard types are 71,75,76
  if (System.Convert.ToInt16(cardtype) in range(70,80) and payref.Length in (range(15,16))):
    paymentRefOk = true
  controlDigit = System.Convert.ToInt16(payref.Last().ToString())
  stringWithoutCheckDigit = payref.Substring(0, payref.Length-1)
  multiplier = 1
  #calculate and compare control digit
  isModCalcOk = false
  sumCalc = 0
  if(paymentRefOk == true):
    sumCalc = 0
    pos = 2
    multiplier = 1
    for item in stringWithoutCheckDigit.Reverse():
      value = System.Convert.ToInt16(item.ToString())
      toAdd = (value*pos)/10 + (value*pos) % 10
      sumCalc = sumCalc + toAdd
      pos = pos - multiplier
      multiplier = -multiplier
    modRes = 10 - (sumCalc % 10)
    if(modRes == 10):
      modRes = 0
    if(modRes == controlDigit):
      isModCalcOk = true
      resultStr = (cardtype + payref + supplier)
      invoice.PaymentReference = payref
    if(isModCalcOk == false):
      AddError(string.Format("The FIK number {0} is not valid, Control digit is {1} but expected value is {2}.", inputValue, controlDigit, modRes))
#else:
if(not blnEmpty and (not paymentRefOk)):
	AddError(string.Format("The FIK number {0} is not correct, paymentreference must be 15-16 chars and creditor must be 8 chars long", inputValue ))
invoice.CustomField_Boolean5 = true
 

Move taxes to line level
Taxes are often treated differently in the US (Sales Tax) than in Europe and Canada (Value Added Tax) and it is sometimes moved down to line level and an Exception Type for order based invoices (often if the client wants to add the taxes to the cost to the goods).

As implemented at NIC Global


#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
 
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
if(invoice.InvoiceType == "Medius.OrderbasedInvoice.Entities.OrderbasedInvoice"):  
  api = GetAPI[of MasterDataBusinessRuleAPI]()
  MetaAPI = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
  grossAmount = invoice.Gross
  vatAmount = invoice.Tax
  netAmount = invoice.Net
  if vatAmount == null:
  	vatAmount = 0
  if netAmount == null:
  	netAmount = grossAmount - vatAmount        
  #move tax if it isn't zero  
  if vatAmount != 0:
    newInvoiceLine = Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoiceLine()
    newInvoiceLine.UnitPrice = vatAmount
    newInvoiceLine.Amount = vatAmount
    newInvoiceLine.Quantity = 1
    newInvoiceLine.ItemNumber = "Tax"
    newInvoiceLine.ItemDescription = "Tax"
    invoice.Lines.Add(newInvoiceLine)
    invoice.Tax = 0
    invoice.Net = grossAmount
    MetaAPI.AddHistoryEntry("PO invoice tax","Moved tax amount from header to line level")



As implemented at Hayneedle


#Author: Oskar Sivieri-Persson
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#This is part of a BR in their environment.. They also manipulate invoice lines in the same BR.
 
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
MetaAPI = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
grossAmount = invoice.Gross
vatAmount = invoice.Tax
netAmount = invoice.Net
if vatAmount == null:
  vatAmount = 0
if netAmount == null:
  netAmount = grossAmount - vatAmount        
  #move tax if it isn't zero  
if vatAmount != 0:
  newInvoiceLine = Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoiceLine()
  newInvoiceLine.UnitPrice = vatAmount
  newInvoiceLine.Amount = vatAmount
  newInvoiceLine.Quantity = 1
  newInvoiceLine.ItemNumber = "TAX"
  newInvoiceLine.ItemDescription = "Tax"
  invoice.Lines.Add(newInvoiceLine)
  invoice.Tax = 0
  invoice.Net = grossAmount
  MetaAPI.AddHistoryEntry("Tax","Moved tax amount from header to line level")
Similar rule in GIT: http://git.medius.local/projects/CBBR/repos/apibasedbusinessrules/browse/EdiDocumentImportLookup/CodeVatOnSeparateLine.bre

Add Label based on...
Adding labels to invoices according to specific logic has turned out to be a very popular application of the API based BRs. It facilitiates the splitting of work between AP staff, certain type of reporting, as well as special processing or expedited processing of certain invoices. 

...Supplier Name
As implemented at Ready Pac, NewMarket Services, Hayneedle


#Author: Oskar Sivieri-Persson
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
 
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
for identifier in invoice.SupplierIdentifiers:
  supplier = api.GetSuppliersByIdentifier(identifier.IdentifierType, identifier.IdentifierValue).FirstOrDefault();
  #If we find one, leave the loop
  if supplier != null:
    break
if(supplier != null):  
  metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
  supplierChar = supplier.Name.Substring(0,1).ToUpper()
  if(char.IsLetter(supplierChar[0])):
    metaApi.AddLabel(supplierChar)
    metaApi.AddHistoryEntry("Label added", "Label added based off the first letter in the Supplier name.")
  else:
    metaApi.AddLabel("Numeric/Special")
    metaApi.AddHistoryEntry("Label added", "Label added based off the first (non-alphabetical) character in the Supplier name.")
GIT Link: http://git.medius.local/projects/CBBR/repos/apibasedbusinessrules/browse/EdiDocumentImportLookup/SetLabelBasedOffSupplierName.bre

...Combination of taxes on Invoice and currency on Supplier



As implemented at Quaker


#Author: Oskar Sivieri-Persson
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Set taxes to zero, add label
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
MetaAPI = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
MetaAPI.AddHistoryEntry("Tax","Executing rule for US Sales Tax")
#if not string.IsNullOrEmpty(invoice.CurrencyCode): - This will not be set until after API based BRs are executed (at least if not coming on the invoice itself)
for identifier in invoice.SupplierIdentifiers:
  supplier = api.GetSuppliersByIdentifierWithoutType(identifier.IdentifierValue).FirstOrDefault();
  if supplier != null:
    break
if supplier != null:
  MetaAPI.AddHistoryEntry("Tax","Vendor found")
  grossAmount = invoice.Gross
  taxAmount = invoice.Tax
  if taxAmount == null:
    taxAmount = 0
  currencyCode = supplier.CurrencyCode
  MetaAPI.AddHistoryEntry("Tax","Currency set on vendor is " + currencyCode)
  if taxAmount != 0 and currencyCode == "USD":
    invoice.CustomField_Numeric3 = taxAmount
    invoice.Tax = 0
    invoice.Net = grossAmount
    MetaAPI.AddHistoryEntry("Tax","Tax encountered on US invoice, adding label")
    MetaAPI.AddLabel("Sales Tax")



...Custom field on Invoice



As implemented at SMC


#Author: Niclas Stamfjord
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: Set Store ID Label on invoice
#Cast the input edi document to be a EdiSupplierInvoice
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
if invoice.CustomField_Numeric5 == 1.00:
  api.AddLabel("1. Acquisti Carugate")
if invoice.CustomField_Numeric5 == 2.00:
  api.AddLabel("2. Acquisti Carsoli")
if invoice.CustomField_Numeric5 == 3.00:
  api.AddLabel("3. Acquisti Italia")



As implemented at Murphy-Hoffman Company


#Author: Oskar Sivieri-Persson
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
 
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
if(invoice.CustomField_Boolean5 == true):
  metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
  metaApi.AddHistoryEntry("Label added", "Label added as there is Sales Tax on the invoice")
  metaApi.AddLabel("Sales Tax")



As implemented at Endries International


#Author: Oskar Persson, using "SetLabelIfOrderIsMissing" as template
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
 
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
metaApi.AddLabel(invoice.CustomField_Text1)
metaApi.AddHistoryEntry("Label added", "Label added based off the batch number.")
Similar rule in GIT:  http://git.medius.local/projects/CBBR/repos/apibasedbusinessrules/browse/EdiDocumentImportLookup/DiscountLabel.bre

...Custom field on Supplier
As implemented at Murphy-Hoffman Company


#Author: Oskar Sivieri-Persson
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
 
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
for identifier in invoice.SupplierIdentifiers:
  supplier = api.GetSuppliersByIdentifierWithoutType(identifier.IdentifierValue).FirstOrDefault();
  if supplier != null:
    break
if supplier != null:
  if(supplier.CustomField_Boolean1 == true):
    metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
    metaApi.AddHistoryEntry("Label added", "Label added as the vendor is marked as a potential discount vendor")
    metaApi.AddLabel("Discount")



As implemented at Ready Pac


#Author: Oskar Sivieri-Persson
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
for identifier in invoice.SupplierIdentifiers:
  supplier = api.GetSuppliersByIdentifierWithoutType(identifier.IdentifierValue).FirstOrDefault();
  if supplier != null:
    break
if supplier != null:
  classification = supplier.CustomField_Text2
  metaApi.AddHistoryEntry("Label added", "Label added based off the Supplier category.")
  metaApi.AddLabel(classification)
...Custom Field on Purchase Order
As implemented at Murphy-Hoffman Company


#Author: Oskar Sivieri-Persson
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#On 7/26/2017 the rule was extended to also label invoices connected to ETU, Truck and RO orders 
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
if(invoice.InvoiceType == "Medius.OrderbasedInvoice.Entities.OrderbasedInvoice"):
  api = GetAPI[of MasterDataBusinessRuleAPI]()
  for identifier in invoice.SupplierIdentifiers:
    supplier = api.GetSuppliersByIdentifierWithoutType(identifier.IdentifierValue).FirstOrDefault();
    if supplier != null:
      break
if supplier != null:
  order = api.GetPurchaseOrder(invoice.OrderIdentifier, supplier.SupplierId)
  if(order != null):
    if(order.CustomField_Text1 == 'POLICY'):
      metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
      metaApi.AddHistoryEntry("Label added", "Label added as the referenced order is marked as a Policy Order")
      metaApi.AddLabel("Policy")
    if(order.CustomField_Text1 == 'ETU'):
      metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
      metaApi.AddHistoryEntry("Label added", "Label added as the referenced order is marked as an ETU Order")
      metaApi.AddLabel("ETU")
    if(order.CustomField_Text1 == 'RO'):
      metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
      metaApi.AddHistoryEntry("Label added", "Label added as the referenced order is marked as a RO Order")
      metaApi.AddLabel("RO")
    if(order.CustomField_Text1 == 'TRUCK'):
      metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
      metaApi.AddHistoryEntry("Label added", "Label added as the referenced order is marked as a Truck Order")
      metaApi.AddLabel("Truck")
Similar rule in GIT: http://git.medius.local/projects/CBBR/repos/apibasedbusinessrules/browse/EdiDocumentImportLookup/SetLabelIfOrderIsMissing.bre

...Combination of Custom Field on Invoice & Supplier
As implemented at Kent


#Author: Karl A
#Perspective: EdiDocumentImportLookup
#Operates on: EdiSupplierInvoice
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
MetadataAPI = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
MasterdataAPI = GetAPI[of MasterDataBusinessRuleAPI]()
for identifier in invoice.SupplierIdentifiers:
  supplier = MasterdataAPI.GetSuppliersByIdentifierWithoutType(identifier.IdentifierValue).FirstOrDefault();
  if supplier != null:
    break
#Any invoice with Sales Tax on line level (in MFXI) will upon import have a custom Boolean field 
#called "Sales Tax" set to Yes (True) upon import. If there is no Sales Tax it will be set to No (False).    
invoice.CustomField_Boolean1 = false
for line in invoice.Lines:  
  if line.ItemNumber == 'SalesTax' and line.Amount != 0.00:
    invoice.CustomField_Boolean1 = true
#Any invoice associated with a vendor record where 
#"Potential Use Tax" is set to Yes (True) will upon import have a custom Boolean 
#field called "Potential Use Tax Vendor"  ("Custom Boolean Field 2") set to Yes (True) 
#upon import. If the field is set to No (False) or not set, the corresponding field on 
#the invoice will be set to No (False) on the invoice.
if supplier.CustomField_Boolean2 == true:
  invoice.CustomField_Boolean2 = true
else:
  invoice.CustomField_Boolean2 = false
#If the custom field "Sales Tax" is set to No (False), AND the custom field "Potential Use Tax" 
#is set to Yes (True) the invoice will have a label called "Potential Use Tax" added to it upon import. 
#There will also be an entry made to the Invoice History if the label is added.
if invoice.CustomField_Boolean1 == false and supplier.CustomField_Boolean2 == true:
  MetadataAPI.AddHistoryEntry("Invoice Tax","Potential Use Tax Invoice Detected","")
  MetadataAPI.AddLabel("Potential Use Tax")  



As implemented at Silver Eagle


#Author: Oskar Sivieri-Persson
#Perspective: EDIDocumentImporDataValidator
#Operates on: EdiSupplierInvoice
#Description: This rule will add labels to the invoice based off custom fields on the invoice or the order
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
for identifier in invoice.SupplierIdentifiers:
  supplier = api.GetSuppliersByIdentifierWithoutType(identifier.IdentifierValue).FirstOrDefault();
  if supplier != null:
    break
if supplier != null:
  TaxVendor = supplier.CustomField_Boolean2  
  if TaxVendor == true:
    metaApi.AddLabel("Tax")
    metaApi.AddHistoryEntry("Label added", "Label added based on the Tax Vendor flag in the Supplier settings")
if invoice.CustomField_Text4 != null:
  Description = invoice.CustomField_Text4.ToUpper()
  if Description == "CR":
    metaApi.AddLabel("Check Request")
    metaApi.AddHistoryEntry("Label added", "Label added based on CR being found in Description field")
  if Description == "AR":
    metaApi.AddLabel("AR Refund")
    metaApi.AddHistoryEntry("Label added", "Label added based on AR being found in Description field")
...Combination of Custom Field on Invoice & Company
As implemented at Cineplex


#Author: Oskar Persson
#Perspective: EDIDocumentImporDataValidator
#Operates on: EdiSupplierInvoice
#Description: This rule will add a label where there is a mismatch between the buyer Id from RS and what was taken from the order number
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
for identifier in invoice.SupplierIdentifiers:
  supplier = api.GetSuppliersByIdentifierWithoutType(identifier.IdentifierValue).FirstOrDefault();
  if supplier != null:
    break
if supplier != null and System.String.IsNullOrEmpty(invoice.CustomField_Text2) == false:
  if invoice.CustomField_Text2 != api.CurrentCompany.CompanyId:
    metaApi.AddLabel("Company Mismatch")
    metaApi.AddHistoryEntry("Label added", "Label added based on company mismatch - Company code in the Order Number VS the Buyer ID from ReadSoft")  
...Payment terms on the Supplier
As implemented at Dentsply


#Author: Oskar Sivier-Persson
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
metaApi.AddHistoryEntry("Automatic labeling", "Rule for intercompany labeling executed")
supplier = api.GetSuppliersByIdentifiers(invoice.SupplierIdentifiers).FirstOrDefault()
if(supplier != null):  
#  metaApi.AddHistoryEntry("Automatic labeling", "Supplier Identified")
#AX & M3 Companies
  if supplier.PaymentTerm.EndsWith(";ICO"): 
    metaApi.AddLabel("Intercompany")
    metaApi.AddHistoryEntry("Label added", "Label added based off the Supplier Payment Terms ICO")
#BPCS Companies
  if supplier.PaymentTerm.EndsWith(";I"): 
    metaApi.AddLabel("Intercompany")
    metaApi.AddHistoryEntry("Label added", "Label added based off the Supplier Payment Terms I")
  if supplier.PaymentTerm.EndsWith(";Y2"): 
    metaApi.AddLabel("Intercompany")
    metaApi.AddHistoryEntry("Label added", "Label added based off the Supplier Payment Terms Y2")
  #AddError(supplier.PaymentTerm.ToString())
Utility Vendors - Set Invoice # for vendors marked as Utilty vendors to Scanned Value + Invoice Date
It is common practice among certain type of vendors to not include an invoice number on their invoices. Clients often enter the account number (listed on the invoice) and add on the invoice date when entering the invoice in their ERP to create a unique invoice #. For some clients we ahave crated business rules that look at a custom boolean field on the Supplier to determine if it should execute logic assuming that an account number has been captured as the invoice # and that it should be manipulated in order to generate an acceptable invoice #. Below is a typical description of such an "enhancement".

The format will be: [10 last characters in Invoice Number]/MMYY

Whatever is in the Invoice Number field already will be stripped of special characters and truncated to a maximum of 10 characters, to allow for the 5 characters for the date/delimiter and still staying under the 15-character maximum in the ERP.

For example, if 300-1988-537 is scanned in ReadSoft as the Invoice Number:

The resulting Invoice Number would be:  3001988537/0615

That way there would also be no problems caused by repeatedly using Invalidate & Edit.

As implemented at Silver Eagle


#Author: Oskar Persson
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: This rule will modify the invoice numbers for invoices marked as Utility Vendors
 
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
 
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
 
for identifier in invoice.SupplierIdentifiers:
  supplier = api.GetSuppliersByIdentifierWithoutType(identifier.IdentifierValue).FirstOrDefault();
  if supplier != null:
    break
 
if supplier != null:
  UtilityVendor = supplier.CustomField_Boolean1
  if UtilityVendor == true:
    metaApi.AddHistoryEntry("Utility Vendor", "Invoice number modified")
    InvoiceDate = invoice.InvoiceDate
    #We only want digits
    NewInvoiceNumber = String.Concat(invoice.InvoiceNumber.Where(Char.IsDigit))
    #If more than 10 chars, we only want the first 10 of those digits
    if NewInvoiceNumber.Length >= 10:
    	NewInvoiceNumber = NewInvoiceNumber.Substring(0,10)
    #We want to add a \ followed by MMYY from the Invoice Date
    NewInvoiceNumber = String.Concat(NewInvoiceNumber, "\\",invoice.InvoiceDate.ToString().Substring(0,2), invoice.InvoiceDate.ToString().Substring(8,2))
    invoice.InvoiceNumber = NewInvoiceNumber



As implemented at Endries International


#Author: Oskar Persson
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: This rule will modify the invoice numbers for invoices from vendors marked as Utility Vendors (custom boolean field 1 on the Supplier)
#It will take the last 10 digits of the account number (initially scanned as the invoice number) and add a suffix based off the invoice date
#It needs to take Invalidate & Edit into account...
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
for identifier in invoice.SupplierIdentifiers:
  supplier = api.GetSuppliersByIdentifier('FINANCIAL_SYSTEM', identifier.IdentifierValue).FirstOrDefault();
  #If we find one, leave the loop
  if supplier != null:
    break
if supplier != null:
  UtilityVendor = supplier.CustomField_Boolean1
  if UtilityVendor == true:
    metaApi.AddHistoryEntry("Utility Vendor", "Invoice number modified")
    InvoiceDate = invoice.InvoiceDate
    #In case this is an Invalidate & Edit, we only want chars from before the delimiter
    if invoice.InvoiceNumber.Contains("/"):
      NewInvoiceNumber = invoice.InvoiceNumber.Substring(0,invoice.InvoiceNumber.IndexOf("/"))
    else: 
      NewInvoiceNumber = invoice.InvoiceNumber
    #We only want digits
    NewInvoiceNumber = String.Concat(NewInvoiceNumber.Where(Char.IsDigit))
    #If more than 10 chars, we only want the last 10 of those digits
    if NewInvoiceNumber.Length >= 10:
    	NewInvoiceNumber = NewInvoiceNumber.Substring(NewInvoiceNumber.Length - 10,10)
    #We want to add a / followed by MMYY from the Invoice Date
    NewInvoiceNumber = String.Concat(NewInvoiceNumber, "/",invoice.InvoiceDate.ToString().Substring(0,2), invoice.InvoiceDate.ToString().Substring(8,2))
    #AddError(NewInvoiceNumber)
    invoice.InvoiceNumber = NewInvoiceNumber



As implemented at Briggs Equipment


#Author: Oskar Sivier-Persson and Daniel la Fleur
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: This rule will modify the invoice numbers for invoices marked as Utility Vendors
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
for identifier in invoice.SupplierIdentifiers:
  supplier = api.GetSuppliersByIdentifierWithoutType(identifier.IdentifierValue).FirstOrDefault();
  if supplier != null:
    break
if supplier != null:
  UtilityVendor = supplier.CustomField_Boolean2
  if UtilityVendor == true:
    metaApi.AddHistoryEntry("Utility Vendor", "Invoice number modified")
    InvoiceDate = invoice.InvoiceDate
    NewInvoiceNumber = invoice.InvoiceNumber
    #Find the position of the first character we are looking for
    SpecialCharacterPosition = invoice.InvoiceNumber.IndexOf("-")
    #If character is encountered only preserve the string prior to the character we are looking for (to support Invalidate and edit)
    if SpecialCharacterPosition > 0:
      NewInvoiceNumber = invoice.InvoiceNumber.Substring(0,SpecialCharacterPosition)
    #We want to add a - followed by MMDDYYYY from the Invoice Date
    NewInvoiceNumber = String.Concat(NewInvoiceNumber, "-",invoice.InvoiceDate.ToString().Substring(0,2), invoice.InvoiceDate.ToString().Substring(3,2), invoice.InvoiceDate.ToString().Substring(6,4))
    invoice.InvoiceNumber = NewInvoiceNumber
 

Versatile utility rule. Change invoice number length and format on line 44. Cleaning options of invoice number can be changed on line 46



#Original author: Daniel Karlsson
#Perspective: EdiDocumentImportLookUpPerspective
#Operates on: EdiSupplierInvoice
#Description: Cleans invoice number based on choices
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
import Math
def CleanInvoiceNumber(invoiceNumber, cleaningType, metaApi):
  cleanDict = {'Remove special characters': '[^0-9a-zA-Z]+', 'Remove spaces': ' ', 'Keep only numeric': '[^0-9]+', 'Remove alpha': '[a-zA-Z]+'}
  output = invoiceNumber
  for item in cleanDict:
    if item.Key in cleaningType:
      metaApi.AddHistoryEntry('Cleaning of invoice number:', item.Key)
      output = System.Text.RegularExpressions.Regex.Replace(invoiceNumber,item.Value,"")
  return output
def GetUtilityFormat(month, year, invoiceNumber, utilityFormat):
  monthDict = {1:'01',2:'02',3:'03',4:'04',5:'05',6:'06',7:'07',8:'08',9:'09'}
  month = monthDict[month] or month
  dateFormat = {'MMYY': '\\' + month + year.ToString().Substring(2), 'MMYYYY': '\\' + month + year}
  if invoiceNumber.Length >= utilityFormat['Max Length'] - utilityFormat['Date Format'].Length() - 1:
    invoiceNumber = invoiceNumber.Substring(0, utilityFormat['Max Length'] - utilityFormat['Date Format'].Length() - 1)
  return invoiceNumber + dateFormat[utilityFormat['Date Format']]
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
if invoice is null:
  return
api = GetAPI[of MasterDataBusinessRuleAPI]()
metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
for identifier in invoice.SupplierIdentifiers:
  supplier = api.GetSuppliersByIdentifierWithoutType(identifier.IdentifierValue).FirstOrDefault();
  if supplier != null:
    break
if supplier is null or supplier.CustomField_Boolean1 != true:
  return
setUtilityFormat = {'Date Format': 'MMYY', 'Max Length': 20} #set MMYY or MMYYYY and invoice number max length
invoice.InvoiceNumber = CleanInvoiceNumber(invoice.InvoiceNumber,['Keep only numeric'], metaApi)
invoice.InvoiceNumber = GetUtilityFormat(invoice.InvoiceDate.Value.Month, invoice.InvoiceDate.Value.Year, invoice.InvoiceNumber, setUtilityFormat)
metaApi.AddHistoryEntry("Utility Vendor", "Invoice number modified to only numeric and with an added date")
 

 

Modify Order Number
Sometimes we clean up the order number provided by the vendors to make sure we can match the invocie against the correct order without manual intervention. Common scenarios include the client using a prefix to a sequential number, or padding zeroes, when generating their PO numbers. This type of enhancmenet has often been made in the EDI Document mappers. Best practice is to utilize an API based BR.

As implemented at Kent


#Author: Karl A
#Perspective: EdiDocumentImportLookup
#Operates on: EdiSupplierInvoice
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
companyID = api.CurrentCompany.CompanyId
orderPrefix = ''
pad as char = char('0')
if(invoice.InvoiceType == "Medius.OrderbasedInvoice.Entities.OrderbasedInvoice") and companyID != 'K11': #OSP 20170525 exclude K11
  if String.IsNullOrEmpty(invoice.OrderIdentifier):
    cleanedOrderNumber = ""
  else:
    cleanedOrderNumber = invoice.OrderIdentifier
  firstnumberindex = cleanedOrderNumber.IndexOfAny("0123456789".ToCharArray());
  if firstnumberindex != -1:
    dashPosition = cleanedOrderNumber.LastIndexOf('-');
    if dashPosition >= 0:
      cleanedOrderNumber = cleanedOrderNumber.Substring(0, dashPosition)
    cleanedOrderNumber = cleanedOrderNumber.Substring(firstnumberindex).PadLeft(8, pad);
    if cleanedOrderNumber.Length > 8:
      cleanedOrderNumber = cleanedOrderNumber.Substring(cleanedOrderNumber.Length - 8, 8);
    if companyID == 'K01':
      orderPrefix = 'PK'
    elif companyID == 'K02':
      orderPrefix = 'PM'
    elif companyID == 'K11':
      orderPrefix = 'P1'
    elif companyID == 'K12':
      orderPrefix = 'P2'   
    elif companyID == 'K13':
      orderPrefix = 'P3'
    elif companyID == 'K14':
      orderPrefix = 'P4'
    invoice.OrderIdentifier = orderPrefix + cleanedOrderNumber
  for line in invoice.Lines:
    if line.OrderIdentifier:
      cleanedLineOrderNumber = line.OrderIdentifier
      firstnumberindex = cleanedLineOrderNumber.IndexOfAny("0123456789".ToCharArray());
      if firstnumberindex != -1:
        dashPosition = cleanedLineOrderNumber.LastIndexOf('-');
        if dashPosition >= 0:
          cleanedLineOrderNumber = cleanedLineOrderNumber.Substring(0, dashPosition)        
        cleanedLineOrderNumber = cleanedLineOrderNumber.Substring(firstnumberindex).PadLeft(8, pad);
        if cleanedLineOrderNumber.Length > 8:
          cleanedLineOrderNumber = cleanedLineOrderNumber.Substring(cleanedLineOrderNumber.Length - 8, 8);
        line.OrderIdentifier = orderPrefix + cleanedLineOrderNumber






As implemented at WBM


#Author: Karl Arhall & Daniel la Fleur 2018-01-03
#Perspective: EdiDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: This rule will clean up the order number so that it's always PO-NNNNNN
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
companyID = api.CurrentCompany.CompanyId
orderPrefix = ''
pad as char = char('0')
if(invoice.InvoiceType == "Medius.OrderbasedInvoice.Entities.OrderbasedInvoice"):
  if String.IsNullOrEmpty(invoice.OrderIdentifier):
    cleanedOrderNumber = ""
  else:
    cleanedOrderNumber = invoice.OrderIdentifier
  firstnumberindex = cleanedOrderNumber.IndexOfAny("0123456789".ToCharArray());
  if firstnumberindex != -1:
    cleanedOrderNumber = cleanedOrderNumber.Substring(firstnumberindex).PadLeft(6, pad);
    dashPosition = cleanedOrderNumber.LastIndexOf('-');
    if dashPosition >= 0:
      cleanedOrderNumber = cleanedOrderNumber.Substring(0, dashPosition)
    if cleanedOrderNumber.Length > 6:
      cleanedOrderNumber = cleanedOrderNumber.Substring(cleanedOrderNumber.Length - 6, 6);
    orderPrefix = 'PO-'
    invoice.OrderIdentifier = orderPrefix + cleanedOrderNumber
  for line in invoice.Lines:
    line.OrderIdentifier = invoice.OrderIdentifier






As implemented at Dentsply


#Author: Oskar, modifying Karl's old rule
#Perspective: EdiDocumentImportLookup
#Operates on: EdiSupplierInvoice
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
companyID = api.CurrentCompany.CompanyId
orderPrefix = ''
pad as char = char('0')
if(invoice.InvoiceType == "Medius.OrderbasedInvoice.Entities.OrderbasedInvoice"):
  if String.IsNullOrEmpty(invoice.OrderIdentifier):
    oldOrderNumber = ""
  else:
    oldOrderNumber = invoice.OrderIdentifier
  #Want to remove any "-#" suffixes added by the vendor
  dashPosition = oldOrderNumber.LastIndexOf('-');
  if dashPosition >= 0:
    cleanOrderNumber = oldOrderNumber.Substring(0, dashPosition)
  else:
    cleanOrderNumber = oldOrderNumber
  #Remove anything that isn't a digit. We can remove prefixes and add them back later..
  cleanOrderNumber = System.Text.RegularExpressions.Regex.Replace(cleanOrderNumber, "[^0-9]+", "");
  orderNumberLength= 8 #How many digits do we want to pad to
  addPadding = 0 #Should we pad PO#s for invoices for a particular company?
  #We only want to modify the PO# for certain companies, some of them have prefixes or a different length
  if companyID == '044':
    addPadding = 1
  elif companyID == '004':
    addPadding = 1
  elif companyID == '006':
    addPadding = 1
  elif companyID == '007':
    addPadding = 1
  elif companyID == '270':
    addPadding = 1
    orderPrefix = 'PR'
  elif companyID == '057':
    addPadding = 1
  elif companyID == '017':
    addPadding = 1
  elif companyID == '056':
    addPadding = 1
    orderPrefix = 'PO'
  elif companyID == '210':
    addPadding = 1
    orderPrefix = 'PO'
  elif companyID == '101':
    addPadding = 1
  elif companyID == '174':
    addPadding = 1
  elif companyID == '116':
    addPadding = 1
  elif companyID == '155':
    addPadding = 1
    orderPrefix = 'PO'
  elif companyID == '150':
    addPadding = 1
  elif companyID == '145':
    addPadding = 1
    orderNumberLength= 9
  elif companyID == '091':
    addPadding = 1
    orderPrefix = 'PO'
  elif companyID == '047':
    addPadding = 1
    orderPrefix = 'PO'
  elif companyID == '550':
    addPadding = 1
  #Only do the padding/modifications if addPadding isn't still set to 0
  if addPadding != 0:
    newOrderNumber = orderPrefix + cleanOrderNumber.PadLeft(orderNumberLength, pad);
    invoice.OrderIdentifier = newOrderNumber     
    for line in invoice.Lines:
      if line.OrderIdentifier:
        #Retreive line PO #
        oldLineOrderNumber = line.OrderIdentifier
        dashPositionLine = oldLineOrderNumber.LastIndexOf('-');
        if dashPositionLine >= 0:
          cleanLineOrderNumber = oldLineOrderNumber.Substring(0, dashPositionLine)
        else:
          cleanLineOrderNumber = oldLineOrderNumber
        #Remove anything that isn't a digit
        cleanLineOrderNumber = System.Text.RegularExpressions.Regex.Replace(cleanLineOrderNumber, "[^0-9]+", "")
        #Pad it and add a prefix if there is one
        newLineOrderNumber = orderPrefix + cleanLineOrderNumber.PadLeft(orderNumberLength, pad);
        #Populate the invoice line with the new PO #
        line.OrderIdentifier = newLineOrderNumber



As implemented at Ensign


#Author: Oskar, modifying Karl's old rule
#Perspective: EdiDocumentImportLookup
#Operates on: EdiSupplierInvoice
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
companyID = api.CurrentCompany.CompanyId
orderPrefix = ''
pad as char = char('0')
if(invoice.InvoiceType == "Medius.OrderbasedInvoice.Entities.OrderbasedInvoice"):
  if String.IsNullOrEmpty(invoice.OrderIdentifier):
    oldOrderNumber = ""
  else:
    oldOrderNumber = invoice.OrderIdentifier
  #Want to remove any "-#" suffixes added by the vendor
  dashPosition = oldOrderNumber.LastIndexOf('-');
  if dashPosition >= 0:
    cleanOrderNumber = oldOrderNumber.Substring(0, dashPosition)
  else:
    cleanOrderNumber = oldOrderNumber
  #Remove anything that isn't a digit. We can remove prefixes and add them back later..
  cleanOrderNumber = System.Text.RegularExpressions.Regex.Replace(cleanOrderNumber, "[^0-9]+", "");
  orderNumberLength= 7 #How many digits do we want to pad to
  addPadding = 0 #Should we pad PO#s for invoices for a particular company?
  #Get rid of extra characters, potentially an O captured as 0
  if cleanOrderNumber.Length > orderNumberLength:
    cleanOrderNumber = cleanOrderNumber.Substring(cleanOrderNumber.Length-orderNumberLength)
  #We only want to modify the PO# for certain companies, some of them have prefixes or a different length
  if companyID == 'EDI':
    addPadding = 1
    orderPrefix = 'PO'
  elif companyID == 'USR':
    addPadding = 1
    orderPrefix = 'USR'
  elif companyID == 'USC':
    addPadding = 1
    orderPrefix = 'USC'
  elif companyID == 'UST':
    addPadding = 1
    orderPrefix = 'UST'
  elif companyID == 'OFS':
    addPadding = 1
    orderPrefix = 'OFS'
  #Only do the padding/modifications if addPadding isn't still set to 0
  if addPadding != 0:
    newOrderNumber = orderPrefix + cleanOrderNumber.PadLeft(orderNumberLength, pad);
    invoice.OrderIdentifier = newOrderNumber    
    for line in invoice.Lines:
      if line.OrderIdentifier:
        #Retreive line PO #
        oldLineOrderNumber = line.OrderIdentifier
        dashPositionLine = oldLineOrderNumber.LastIndexOf('-');
        if dashPositionLine >= 0:
          cleanLineOrderNumber = oldLineOrderNumber.Substring(0, dashPositionLine)
        else:
          cleanLineOrderNumber = oldLineOrderNumber
        #Remove anything that isn't a digit
        cleanLineOrderNumber = System.Text.RegularExpressions.Regex.Replace(cleanLineOrderNumber, "[^0-9]+", "")
         #Get rid of extra characters, potentially an O captured as 0
  		if cleanLineOrderNumber .Length > orderNumberLength:
    		cleanLineOrderNumber = cleanLineOrderNumber.Substring(cleanLineOrderNumber.Length-orderNumberLength)
		#Pad it and add a prefix if there is one
        newLineOrderNumber = orderPrefix + cleanLineOrderNumber.PadLeft(orderNumberLength, pad);
        #Populate the invoice line with the new PO #
        line.OrderIdentifier = newLineOrderNumber






Set custom field on Invoice Head
Set boolean custom field on invoice depending on criteria on vendor. In this case the validation code check if term on vendor is "Credit Card" and from that determines if boolean cusotm field on invoice should be set to true or false. 

As implemented at Andrews


#Author: Johan Jansson
#Perspective: EdiDocumentImportLookup
#Operates on: EdiSupplierInvoice
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
for identifier in invoice.SupplierIdentifiers:
  supplier = api.GetSuppliersByIdentifierWithoutType(identifier.IdentifierValue).FirstOrDefault();
  if supplier != null:
    break
if supplier != null:
  #if supplier.PaymentTerm == supplier.CompanyId + ";CREDIT CARD":
  if supplier.PaymentTerm.Contains("CREDIT CARD"):
    invoice.CustomField_Boolean1 = true
  else:
    invoice.CustomField_Boolean1 = false



Update Invoice with Payment Information
It is not uncommon for american clients to request their invocies to be updated with additional paymentinformaiton once the invoice has been paid. This typically involces check #, check date, and payment amount. Having this information avaialble in MediusFlow makes it avaialble to a lot of end users who no longer has to go to AP for payment information and can provide it to the vendor directly if necessary. Sometimes also facilitates certain approval and audit processes. 

As implemented at Silver Eagle


#Perspective: IntegrationMessageImport
#Operates on: ExpenseInvoice / OrderbasedInvoice (there is a copy of the rule for each document type)
 
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
#Cast the integration document to the actual type
responseData = IntegrationDocument as Medius.PurchaseToPay.Integrations.IntegrationResponseActualPaymentDate
#Get the api
api = GetAPI[of IntegrationMessageBusinessRuleAPI]()
#Set the custom fields
api.SetTextCustomField2(responseData.CustomField_Text2)
api.SetTextCustomField3(responseData.CustomField_Text3)



As implemented at Cineplex


#Author: Johan J
#Perspective: IntegrationMessageImportPerspective
#Operates on: Medius.PurchaseToPay.Entities.SupplierInvoice
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
#Cast the integration document to the actual type
responseData = IntegrationDocument as Medius.PurchaseToPay.Integrations.IntegrationResponseMessage
#Get the api
api = GetAPI[of IntegrationMessageBusinessRuleAPI]()
#Set the custom fields
if(responseData.CustomField_Numeric5.HasValue):
  api.SetNumericCustomField5(responseData.CustomField_Numeric5.Value)
api.SetTextCustomField4(responseData.CustomField_Text4)
api.SetTextCustomField5(responseData.CustomField_Text5)
Similar rule in GIT: http://git.medius.local/projects/CBBR/repos/apibasedbusinessrules/browse/IntegrationMessageImportPerspective/AddCheckNumberToInvoiceHeadFreeText.bre

Less commonly used
This section lists more unique enhancements that are less likely to have widespread application.

Copy custom field to coding dimension on an Expense invoice
As implemented at Lush


#Author: Karl A & Ro
#By doing an import, it's possible to map a namespace to the api and tell the rule where it is.
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
#Cast the input edi document to be a EdiSupplierInvoice
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
#rado
api = GetAPI[of MasterDataBusinessRuleAPI]()
costcenter = invoice.CustomField_Text3
if string.IsNullOrEmpty(costcenter):
return
#1: Proceed with logic only for expense invoices
if(invoice.InvoiceType == "Medius.ExpenseInvoice.Entities.ExpenseInvoice"):
companyID = api.CurrentCompany.CompanyId
MetaAPI = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
MasterDataAPI = GetAPI[of MasterDataBusinessRuleAPI]()
dimValue = MasterDataAPI.GetDimensionValue(costcenter, "Dimension2")
#dimValue8 = MasterDataAPI.GetDimensionValue(companyID,"Dimension8")
if(dimValue != null):
invoice.CodingLines.Clear()
invoice.Lines.Clear()
newline = Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoiceLine()
newline.Quantity = 1
newline.Amount = invoice.Gross
newline.UnitPrice = newline.Amount
invoice.Lines.Add(newline)
codingLine = invoice.AddNewCodingLine()
codingLine.Dimensions.Dimension2 = dimValue.Value
#codingLine.Dimensions.Dimension8 = dimValue8.Value
codingLine.LineNumber= 1
#for line in invoice.CodingLines:
#line.Dimensions.Dimension2 = dimValue.Value
else:
MetaAPI.AddHistoryEntry("Invalid cost center","Could not find cost center {0}",costcenter)
Set Due Date
As implemented at Murphy-Hoffman Company


#Author: Oskar Sivieri-Persson
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
invoice.DueDate = date.Parse("9/9/9999")
Set due date from cash discount
Set due date from cash discount


#Author: Dan Göransson
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice.
#Supplier.CustomField_Text2 = Cash discount
#Supplier.Customfield_Boolean1 = If supplier has cash discount
#Supplier.Customfield_Text3 = Number of days on cash discount
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
for identifier in invoice.SupplierIdentifiers:
  supplier = api.GetSuppliersByIdentifierWithoutType(identifier.IdentifierValue).FirstOrDefault();
  #If we find one, leave the loop
  if supplier != null:
    break
if(supplier != null):
  #Check Cash Discount on Supplier
  sFtx = supplier.CustomField_Boolean1
  sCD = supplier.CustomField_Text2
  sCDDays = supplier.CustomField_Text3
  if (sFtx == true):
    invoice.CustomField_Text2 = sCD
    metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
    metaApi.AddLabel("CashDiscount")
    if (int.Parse(sCDDays) > 0):
      invoice.CustomField_DateTime1 = invoice.InvoiceDate.Value.AddDays(int.Parse(sCDDays))



Validate Item #
As implemented at MOM's Organic Market


import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
supplier = null
#Go through all supplier identifiers
for identifier in invoice.SupplierIdentifiers:
  supplier = api.GetSuppliersByIdentifier("FINANCIAL_SYSTEM", identifier.IdentifierValue).FirstOrDefault();
  if supplier != null:
    break
  supplier = api.GetSuppliersByIdentifier("EXTERNAL_SYSTEM_ID", identifier.IdentifierValue).FirstOrDefault();
  if supplier != null:
    break
catapultInvoice=false
if invoice.CustomField_Boolean1.HasValue:
  catapultInvoice = invoice.CustomField_Boolean1.Value
if catapultInvoice:
  if supplier != null:
      if invoice.Lines.Any():
        lineItem = invoice.Lines[0].ItemNumber
        if lineItem is not null:
          for line in invoice.Lines:
          	if line.ItemNumber.ToLower()!="discount" and line.ItemNumber.ToLower()!="deliverycost" and line.ItemNumber.ToLower()!="salestax":
              supplierItems = api.GetSupplierItems(line.ItemNumber, supplier.SupplierId)            
              if supplierItems.Count() == 0:
                if String.IsNullOrEmpty(line.ItemNumber):
                  AddError("Error on line, Item number not provided." )
                else:
                  AddError("The item " + line.ItemNumber + " does not exist in the item list for supplier " + supplier.SupplierId)
        else:
          AddError("Error on line, item number not provided")
      else:    
          AddError("Catapult invoices must have lines")
  else:
      AddError("No supplier found")
Remove coding lines
As implemented at MOM's Organic Market


#Author: 
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Limitation: Coding line is created with 0 amount if many invoice lines exists.
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import Medius.PurchaseToPay.Platform.RuleAPI.InvoiceReclassification from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable
import System.Linq
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
if(invoice.IsExpenseInvoice() == true and invoice.Lines.Count() > 1):
  invoice.CodingLines.Clear()
  invoice.AddNewCodingLine()
Manipulate Invoice Lines
This specialized enhancement make sure that certain types of invoice lines matches up against provided order data, and if ensure that discounts always have negative amounts.

As implemented at Hayneedle


#Author: Oskar Sivieri-Persson
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#This is part of a BR in their environment.. They also move tax.
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
for line in invoice.Lines:
  if line.ItemNumber == 'Advertising Allowance':
    line.ItemNumber = 'ADVERT'
    line.Amount = Math.Abs(line.Amount)*(-1)
    line.UnitPrice = Math.Abs(line.Amount)*(-1) #Getting an error message if I try to use UnitPrice.. Quantity will be one anyway..
  elif line.ItemNumber == 'Defect Allowance':
    line.ItemNumber = 'DEFECT'
    line.Amount = Math.Abs(line.Amount)*(-1)
    line.UnitPrice = Math.Abs(line.Amount)*(-1)
  elif line.ItemNumber == 'DeliveryCost':
    line.ItemNumber = 'FREIGHT'
  elif line.ItemNumber == 'Drop Ship':
    line.ItemNumber = 'DROPSHIPFEE'
  elif line.ItemNumber == 'Misc Allowance':
    line.ItemNumber = 'MISC'
    line.Amount = Math.Abs(line.Amount)*(-1)
    line.UnitPrice = Math.Abs(line.Amount)*(-1)
  elif line.ItemNumber == 'Other Charges':
    line.ItemNumber = 'OTHER'
  elif line.ItemNumber == 'Other Discounts':
    line.ItemNumber = 'OTHER'
    line.Amount = Math.Abs(line.Amount)*(-1)
    line.UnitPrice = Math.Abs(line.Amount)*(-1)
  elif line.ItemNumber == 'Preference Allowance':
    line.ItemNumber = 'PREFERENCE'
    line.Amount = Math.Abs(line.Amount)*(-1)
    line.UnitPrice = Math.Abs(line.Amount)*(-1)
  elif line.ItemNumber == 'Rebate':
    line.ItemNumber = 'REBATE'
    line.Amount = Math.Abs(line.Amount)*(-1)
    line.UnitPrice = Math.Abs(line.Amount)*(-1)
  elif line.ItemNumber == 'Site Placement':
    line.ItemNumber = 'SITEPLACEMENT'
    line.Amount = Math.Abs(line.Amount)*(-1)
    line.UnitPrice = Math.Abs(line.Amount)*(-1)
Remove special characters from the Invoice Number
This enhancement removes any character from the invoice number that isn't numeric or alphabetical

As implemented at Dentsply


#Author: Oskar Sivieri-Persson
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: Remove any character from the invoice number that isn't a digit or alphabetical
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
metaAPI = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
dirtyInvoiceNumber = invoice.InvoiceNumber
cleanInvoiceNumber = System.Text.RegularExpressions.Regex.Replace(dirtyInvoiceNumber, "[^0-9a-zA-Z]+", "");
#AddError("Clean InvoiceNumber: " + cleanInvoiceNumber)
invoice.InvoiceNumber = cleanInvoiceNumber
metaAPI.AddHistoryEntry("Invoice number cleaned", "Custom rule applied to clean invoice number, original value was: " + dirtyInvoiceNumber)



As implemented at NIC Global, also allows spaces and dashes (-)


#Author: Oskar Sivieri-Persson
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: Remove any character from the invoice number that isn't a digit or alphabetical
#DOES allow spaces and dashes (minus sign)
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
metaAPI = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
dirtyInvoiceNumber = invoice.InvoiceNumber
cleanInvoiceNumber = System.Text.RegularExpressions.Regex.Replace(dirtyInvoiceNumber, "[^0-9a-zA-Z- ]+", "");
#AddError("Clean InvoiceNumber: " + cleanInvoiceNumber)
invoice.InvoiceNumber = cleanInvoiceNumber
metaAPI.AddHistoryEntry("Invoice number cleaned", "Custom rule applied to clean invoice number, original value was: " + dirtyInvoiceNumber)
As implemented at Ahlsell (allows .-\/_)
 



#Author: Mikael Ivarsson
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: Cleans invoicenumber of all characters that are not alphanumerical
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
metaAPI = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
dirtyInvoiceNumber = invoice.InvoiceNumber
cleanInvoiceNumber = System.Text.RegularExpressions.Regex.Replace(dirtyInvoiceNumber, "[^0-9a-zA-Z_\\.\\\\/-]", "");
if dirtyInvoiceNumber != cleanInvoiceNumber:
  invoice.InvoiceNumber = cleanInvoiceNumber
  metaAPI.AddHistoryEntry("Invoice number cleaned", "Custom rule applied to clean invoice number, original value was: " + dirtyInvoiceNumber)
Move Line Description to Head
In AX the voucher header description is printed as the descriptions on Checks. This rule will take to description on the first coding line and use this as the header description, so that the information doesn't need to be put in twice.

As implemented at Shentel


#Author: JOJ & DLF
#Perspective: PreCreateIntegrationMessagePerspective
#Operates on: IntegrationSupplierInvoice
#Description: Add coding line description to invoice head field
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
invoice = IntegrationDocument as Medius.PurchaseToPay.Integrations.IntegrationSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
if invoice.OriginalDocumentType == "EXPENSE":
  firstCodingLineDescription = invoice.CodingLines[0].Dimensions.FreeText1
  if firstCodingLineDescription != null:
    invoice.CustomField_Text1 = firstCodingLineDescription
Change the OriginalDocumentType for Payment/Check Requests to Expense
The existing integration would in some cased need to be modified/expended to accommodate the posting messages for Payment Requests.  A workaround is to modify the OriginalDocumentType outbound message in the outbound message. The correlation key would also need to be modified for the integration message as well, hardcoding the document type: "EXPENSE";CompanyExternalSystemId;SupplierExternalSystemId;InvoiceNumber;InvoiceDate. 
This will be piloted at Cobham shortly.

As implemented at Cobham


#Author: Oskar
#Perspective: PreCreateIntegrationMessagePerspective
#Operates on: IntegrationSupplierInvoice
#Description: Modify original document type
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
invoice = IntegrationDocument as Medius.PurchaseToPay.Integrations.IntegrationSupplierInvoice
if invoice.OriginalDocumentType == "PAYMENT_REQUEST":
  invoice.OriginalDocumentType = "EXPENSE"
Remove $0 lines
MediusFlow does not always behave very well if you import invoice lines with 0 value (for example promo goods included in a shipment but not charged for). This rule removes such invoice lines during document import.

As implemented at Briggs Equipment


#Author: Christian T, applied and modified by Oskar Sivieri-Persson
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: APIRemoveInvoiceLinesWithoutAmount
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable
import System.Linq
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
#Check if the invoice object is null 
if invoice is null:
  return
#Check if the invoice invoice typ is PO Based
if(invoice.InvoiceType != "Medius.OrderbasedInvoice.Entities.OrderbasedInvoice"): 
  return
linesToRemove = []
for line in invoice.Lines:
  if line.Amount == 0:
    linesToRemove.Add(line)
for lineToRemove in linesToRemove:
  invoice.Lines.Remove(lineToRemove)
Clean up Invoice Number
Some ERPs does not support certain characters in the invoice number. This rule cleans up the invoice number during document import..

As implemented at NIC Global


#Author: Oskar Sivieri-Persson
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: Remove any character from the invoice number that isn't alphanumeric, a dash or a blank space.
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
metaAPI = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
dirtyInvoiceNumber = invoice.InvoiceNumber
cleanInvoiceNumber = System.Text.RegularExpressions.Regex.Replace(dirtyInvoiceNumber, "[^0-9a-zA-Z- ]+", "");
#AddError("Clean InvoiceNumber: " + cleanInvoiceNumber)
invoice.InvoiceNumber = cleanInvoiceNumber
metaAPI.AddHistoryEntry("Invoice number cleaned", "Custom rule applied to clean invoice number, original value was: " + dirtyInvoiceNumber)
MakeInvoiceNumberUpperCase
This rule will convert the invoice number to uppercase

As implemented at SMC


#Author: Prasit Sengupta
#Perspective: EdiDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: This rule will convert the invoice number to uppercase. 
#import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
#import System.Linq.Enumerable from System.Core
#import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
invoice.InvoiceNumber = invoice.InvoiceNumber.ToUpper()
GroupInformationBasedOnInvoiceLine
Customers received invoice lines from a travel agency. The line contains information about the traveller and the amount. This rule will create unique invoice line per traveller and pre code with the amount of the travellers cost



#Author: Christian Tennstedt
#Perspective: EdiDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: This rule will group information that is sent on invoice line and make coding per unique value
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System.Text.RegularExpressions
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
list = []
for line in invoice.Lines:
  if System.String.IsNullOrEmpty(line.ItemDescription):
    continue
  description = line.ItemDescription
  list.Add(line.ItemDescription)
if (list == null or list.Count() == 0):
  return
employeeList = list.Distinct()
employeeAmountList = []
for employee in employeeList:
  employeeAmount = 0.00
  for line in invoice.Lines:
    if System.String.IsNullOrEmpty(line.ItemNumber):
      continue
    if line.ItemNumber == employee:
      employeeAmount = employeeAmount + line.Amount
  employeeAmountList.Add(employeeAmount)
#Removing all coding lines
if (employeeAmountList.Count() != employeeList.Count()):
  return
invoice.CodingLines.Clear()
invoice.Lines.Clear()
count = 0
for employee in employeeList:
  lineToAdd = Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoiceLine()
  lineToAdd.Quantity = 1
  lineToAdd.Amount = employeeAmountList[count]
  lineToAdd.UnitPrice =  employeeAmountList[count]
  lineToAdd.ItemNumber = employee 
  invoice.Lines.Add(lineToAdd)
  codingLine = invoice.AddNewCodingLine()
  codingLine.LineNumber = invoice.Lines.Count()
  trimEmployee = @/\s+/.Replace(employee,"")
  dim3lookup = api.GetDimensionValue(trimEmployee, "Dimension3")
  if dim3lookup is not null:
    codingLine.Dimensions.Dimension3 = trimEmployee
Contract based invoice - Copy line description of the first coding line to all lines
When creating additional coding lines to a contract based invoice you would like to have the same transaction text as you have on the contract.

As implemented at Shentel


#Author: CEF & DLF
#Perspective: PreCreateIntegrationMessagePerspective
#Operates on: IntegrationSupplierInvoice
#Description: Copy line description of the first coding line to all lines
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
invoice = IntegrationDocument as Medius.PurchaseToPay.Integrations.IntegrationSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
if invoice.OriginalDocumentType == "CONTRACT_BASED":
  firstCodingLineDescription = invoice.CodingLines[0].Dimensions.FreeText1
  for CodingLine in invoice.CodingLines:
    CodingLine.Dimensions.FreeText1 = firstCodingLineDescription
IntegrationMessage - Add supplier name to Ftx1 on Invoice.CustomField_Text1 and coding.customfield_text1 (AX best practice)
AX  Add supplier name to voucher text


#Author: XXXX
#Perspective: PreCreateIntegrationMessagePerspective
#Operates on: Medius.PurchaseToPay.Integrations.IntegrationSupplierInvoice
import System.Linq.Enumerable from System.Core
#Cast the integrationDocument to IntegrationSupplierInvoice
invoice = IntegrationDocument as Medius.PurchaseToPay.Integrations.IntegrationSupplierInvoice
if System.String.IsNullOrEmpty(invoice.CustomField_Text1):
  invoice.CustomField_Text1 = invoice.SupplierName
for codingLine in invoice.CodingLines:
  if (System.String.IsNullOrEmpty(codingLine.Dimensions.FreeText1)):
    codingLine.Dimensions.FreeText1 = invoice.SupplierName
EDIDocumentImportLookup - Sets invoice number length to right most 10 positions
Useful for customers with archaic FX ERP that can't hold many positions in the invoice number field


#Author: Prasit Sengupta & Giorgos Gatzigristos
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: This rule will cut the invoice number to the right most 10 positions
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
if (invoice): 
  invoiceNumber = invoice.InvoiceNumber
  if invoiceNumber.Length > 10:
    invoiceNumber = invoiceNumber.Substring(invoiceNumber.Length-10)
    invoice.InvoiceNumber = invoiceNumber
IntegrationMessageImportPerspective - Rule imports custom fields from response messages
Useful for cases where FX ERP needs to send back more than just the voucher number


#Author: Giorgos Gatzigristos
#Perspective: IntegrationMessageImportPerspective
#Operates on: Medius.PurchaseToPay.Entities.SupplierInvoice
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
#Cast the integration document to the actual type
responseData = IntegrationDocument as Medius.PurchaseToPay.Integrations.IntegrationResponseMessage
#Get the api
api = GetAPI[of IntegrationMessageBusinessRuleAPI]()
#Set the custom fields
api.SetTextCustomField4(responseData.CustomField_Text1)
api.SetTextCustomField5(responseData.CustomField_Text2)
EDIDocumentImportLookup - Sets Due Date to the Invoice Date for Credit Notes
Some clients want to set the Due Date to Invoice Date instead of calculation based on Payment Term


#Author: Giorgos Gatzigristos
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: This rule Sets Due Date to the Invoice Date for Credit Notes
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
if(invoice.Gross < 0):
  invoice.PreferredPaymentDate = invoice.InvoiceDate
  invoice.DueDate = invoice.InvoiceDate
EDIDocumentImportLookup - Rule copies invoice date to invoice.CustomField_DateTime1 for Polish Tax Date field
Useful for Polish client using the logic Tax Reporting Date is the same as Invoice Date.


#Author: Giorgos Gatzigristos
#Perspective: EdiDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: This rule copies invoice date to invoice.CustomField_DateTime1 which is the Tax date field for certain companies
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
#Tax date = invoice date
if (invoice):
	invoice.CustomField_DateTime1 = invoice.InvoiceDate
Add tax deviation to line with biggest taxamount.
Add tax deviation to line with biggest taxamount


#Author: XXXX
#Date:
#Perspective: PreCreateIntegrationMessagePerspective
#Operates on: Medius.Integrations.IntegrationDocument
import System.Linq.Enumerable from System.Core
#Cast the integrationDocument to IntegrationSupplierInvoice
invoice = IntegrationDocument as Medius.PurchaseToPay.Integrations.IntegrationSupplierInvoice
if invoice.CustomField_Text5 == "AX" and invoice.TaxAmount != 0:
  #Adjusting taxdiff        
  greatestTaxAmountLine = 1
  taxLineAmount = 0.00
  greatestTaxAmount = 0
  for taxLine in invoice.TaxLines:
    taxLine.Amount = System.Math.Round(taxLine.Amount,2)
    taxLineAmount = taxLineAmount + taxLine.Amount
    taxLine.NetAmount = taxLineAmount
    if greatestTaxAmount < taxLine.Amount:
      greatestTaxAmount = taxLine.Amount
      greatestTaxAmountLine = taxLine.TaxLineNumber
  if invoice.TaxAmount - taxLineAmount !=0:
    taxDiff = invoice.TaxAmount - taxLineAmount
    if System.Math.Abs(taxDiff) < 1:
      for taxLineChange in invoice.TaxLines:
        if taxLineChange.TaxLineNumber == greatestTaxAmountLine:
          taxLineChange.Amount = taxLineChange.Amount + taxDiff
  #Adjusting NetDiff
  codingLineAmount = 0.00
  greatestCodingLineAmount = 0
  greatestCodingAmountLine = 1
  for CodingLine in invoice.CodingLines:
    CodingLine.Amount = System.Math.Round(CodingLine.Amount,2)
    codingLineAmount = codingLineAmount + CodingLine.Amount
    if greatestCodingLineAmount < CodingLine.Amount:
      greatestCodingLineAmount = CodingLine.Amount
      greatestCodingAmountLine = CodingLine.CodingLineNumber
  if invoice.NetAmount + invoice.RoundingAmount - codingLineAmount !=0:
    codingDiff = invoice.NetAmount + invoice.RoundingAmount - codingLineAmount    
  if System.Math.Abs(codingDiff) < 1:
    for codingLineChange in invoice.CodingLines:
      if codingLineChange.CodingLineNumber == greatestCodingAmountLine:
        codingLineChange.Amount = codingLineChange.Amount + codingDiff
        #invoice.CustomField_Numeric2 = invoice.NetAmount - invoice.RoundingAmount
        #invoice.CustomField_Numeric3 = codingDiff
        #invoice.CustomField_Numeric4 = codingLineAmount  
Reclassifying an Invoice
Reclassifying an Invoice


#Ref: https://mf11documentation.blob.core.windows.net/businessrulesapi/class_medius_1_1_purchase_to_pay_1_1_platform_1_1_rule_a_p_i_1_1_invoice_reclassification.html
#Author: {Author}
#Date: {Date}
#Description: If incoming OrderBased invoice for negative amount, reclass to Expense invoice
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import Medius.PurchaseToPay.Platform.RuleAPI.InvoiceReclassification from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
for identifier in invoice.SupplierIdentifiers:
  supplier = api.GetSuppliersByIdentifierWithoutType(identifier.IdentifierValue).FirstOrDefault();
  if supplier != null:
    break
if supplier != null:
  if invoice.Gross < 0 and invoice.InvoiceType == "Medius.OrderbasedInvoice.Entities.OrderbasedInvoice":
    invoice.CustomField_Text1 = invoice.OrderIdentifier
    invoice.OrderIdentifier = null
    invoice.ChangeToExpenseInvoice()
    metaApi.AddHistoryEntry("Reclass:", "Invoice reclassified from OrderBased to Expense.")
Set Coding Line Description (.FreeText1) to MediusFlow Procurement Order Item Description
Set Coding Line Description (.FreeText1) to MediusFlow Procurement Order Item Description


#Author: {Author}
#Date: {Date}
#Description: Set Coding Line Description (.FreeText1) to MediusFlow Procurement Order Item Description
#Perspective: Medius.Core.Platform.BusinessRuleEngine.Perspectives.APIBased.PreCreateIntegrationMessagePerspective
#Operates on: Medius.Integrations.IntegrationDocument
import System
import System.Linq.Enumerable from System.Core
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
invoice = IntegrationDocument as Medius.PurchaseToPay.Integrations.IntegrationSupplierInvoice
Description = ''
if (not System.String.IsNullOrEmpty(invoice.ImportedOrderIdentifier) and invoice.ImportedOrderIdentifier.Substring(0,2).ToUpper() == 'MF'):
  api = GetAPI[of MasterDataBusinessRuleAPI]()
  for identifier in invoice.SupplierIdentifiers:
    for supplier in api.GetSuppliersByIdentifier(identifier.IdentifierType, identifier.IdentifierValue):
      order = api.GetPurchaseOrder(invoice.ImportedOrderIdentifier, supplier.SupplierId)
      if (order != null):
        break;
  if (order != null):
    for codingLine in invoice.CodingLines:
      Description = order.PurchaseOrderLines[codingLine.POConnectionLineNumbers[0]-1].ItemDescription
      codingLine.Dimensions.FreeText1 = Description



Set Coding Line Dimension Value to Dimension External System Id
Set Coding Line Dimension Value to Dimension External System Id



#Author: {Author}
#Date: {Date}
#Perspective: PreCreateIntegrationMessagePerspective
#Operates on: Medius.Integrations.IntegrationDocument
#Description: Set Coding Line Dimension Value to Dimension External System Id
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common 
import System.Linq.Enumerable from System.Core
api = GetAPI[of MasterDataBusinessRuleAPI]() 
invoice = IntegrationDocument as Medius.PurchaseToPay.Integrations.IntegrationSupplierInvoice
for codingLine in invoice.CodingLines:
  if (not System.String.IsNullOrEmpty(codingLine.Dimensions.Dimension1)):
    dim1lookup = api.GetDimensionValue(codingLine.Dimensions.Dimension1, "Dimension1")
    if dim1lookup is not null: 
      codingLine.Dimensions.Dimension1 = dim1lookup.ExternalSystemId.Substring(dim1lookup.ExternalSystemId.IndexOf(";")+1)
  if (not System.String.IsNullOrEmpty(codingLine.Dimensions.Dimension2)):
    dim2lookup = api.GetDimensionValue(codingLine.Dimensions.Dimension2, "Dimension2")
    if dim2lookup is not null: 
      codingLine.Dimensions.Dimension2 = dim2lookup.ExternalSystemId.Substring(dim2lookup.ExternalSystemId.IndexOf(";")+1)
  if (not System.String.IsNullOrEmpty(codingLine.Dimensions.Dimension3)):
    dim3lookup = api.GetDimensionValue(codingLine.Dimensions.Dimension3, "Dimension3")
    if dim3lookup is not null: 
      codingLine.Dimensions.Dimension3 = dim3lookup.ExternalSystemId.Substring(dim3lookup.ExternalSystemId.IndexOf(";")+1)
  if (not System.String.IsNullOrEmpty(codingLine.Dimensions.Dimension4)):
    dim4lookup = api.GetDimensionValue(codingLine.Dimensions.Dimension4, "Dimension4")
    if dim4lookup is not null: 
      codingLine.Dimensions.Dimension4 = dim4lookup.ExternalSystemId.Substring(dim4lookup.ExternalSystemId.IndexOf(";")+1)
 

Recalculate line amounts from incl. VAT to excl. VAT.
Recalculates line.Amount from incl. VAT to excl. VAT. As implemented at Heutink


#Author: GG
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#This rules recalculates line.Amount from incl. VAT to excl. VAT.
#Based on existence of supplier codes set for High or Low tax compared to what is scanned in ItemDescription. Rules:
#IF supplier.CustomField_Text1 = High = 21% THEN line amount / 1.21
#IF supplier.CustomField_Text2 = Low = 9% THEN line amount / 1.09
#Sets and skips rule on invoice.CustomField_Boolean4 = true
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
for identifier in invoice.SupplierIdentifiers:
  supplier = api.GetSuppliersByIdentifierWithoutType(identifier.IdentifierValue).FirstOrDefault();
  if supplier != null:
    break
#Check if Boolean 4 = true and skip
if(invoice.CustomField_Boolean4 == true):
  return
#Recalculate Line Amount when ItemDescription = supplier.CustomField_Text1 = Including High VAT
for line in invoice.Lines:
	if (not System.String.IsNullOrEmpty(supplier.CustomField_Text1)): 
		if (line.ItemDescription == supplier.CustomField_Text1):
			line.Amount = Math.Round((line.Amount)/(1.21),2,MidpointRounding.AwayFromZero)
			invoice.CustomField_Boolean4 = true
			MetaAPI = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
			MetaAPI.AddHistoryEntry("TaxCodeLineLevelCalculation for 21%","Lines were recalculated from incl. VAT to excl. VAT")
#Recalculate Line Amount when ItemDescription = supplier.CustomField_Text2 = Including Low VAT
	if (not System.String.IsNullOrEmpty(supplier.CustomField_Text2)): 
		if (line.ItemDescription == supplier.CustomField_Text2):
			line.Amount = Math.Round((line.Amount)/(1.09),2,MidpointRounding.AwayFromZero)
			invoice.CustomField_Boolean4 = true
			MetaAPI = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
			MetaAPI.AddHistoryEntry("TaxCodeLineLevelCalculation for 9%","Lines were recalculated from incl. VAT to excl. VAT")
Validating of the KreditorNumber number in FIK nummber 
Validating the KreditorNumber number with the supplier identifiers. This number can be read from the FIK number in payment reference, by substract the last 8 digits in the FIK number:



#Author = Othman Abo Salah
#Description: Validate Kreditornumber for the supplier.
#Objecttype=Medius.Integrations.IntegrationDocument
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
#invoice = EdiDocument as Medius.PurchaseToPay.Integrations.IntegrationSupplierInvoice
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
if invoice.SupplierIdentifiers == null:
  return;
supplier = api.GetSuppliersByIdentifiers(invoice.SupplierIdentifiers).FirstOrDefault()    
if supplier == null:
	return;
Kreditornumber = ""
KreditorNumberInd = 0
if invoice.PaymentReference == null:
  return;
if not (System.String.IsNullOrEmpty(invoice.PaymentReference)):    
  FIKNumber = invoice.PaymentReference
  Kortart = FIKNumber.Substring(0,3);
  Kortart04 = FIKNumber.Substring(0,4);
  if (Kortart.Equals('+71')) or (Kortart04.Contains("04")):
    KreditorNumberInd = FIKNumber.LastIndexOf('+')
if KreditorNumberInd != 0:
	Kreditornumber = FIKNumber.Substring(KreditorNumberInd+1,8)  
if KreditorNumberInd == 0:
  return;
#AddError(Kreditornumber)
IsValid = false
Counter = 0
ValueString =''
if not (System.String.IsNullOrEmpty(Kreditornumber)) and supplier !=null:
  for paymentItem in supplier.PaymentDetails:
      PayValue = paymentItem.Identifiers[0].Value; 
      ValueString = ValueString + ' '+  PayValue
if ValueString.Contains(Kreditornumber):
  return;
else:
  AddError("The kreditornumber in FIK: " +Kreditornumber+ " doesn't validate to the supplier payment information")
Add label based on VAT_REGISTRATION_NUMBER OR supplier currency = GBP + invoice date <1/1/2021 (for Brexit check on UK vendors)
Checks if vendor has UK VAT_REGISTRATION_NUMBER in its supplier identifier OR has the GBP currency and puts a label on it (for stopping in Post Control with a DVR). Client wanted to apply this only to invoices with a invoice date < 1/1/2021:



#Author: GG
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: This rule will Add a label when VAT_REGISTRATION_NUMBER starts with "GB" OR when the supplier currency = GBP and invoice date < 1.1.2020
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
for identifier in invoice.SupplierIdentifiers:
  supplier = api.GetSuppliersByIdentifierWithoutType(identifier.IdentifierValue).FirstOrDefault();
  if supplier != null:
    break
for identifier in supplier.Identifiers:
  if (identifier.IdentifierType == "VAT_REGISTRATION_NUMBER" and identifier.IdentifierValue.Substring(0,2).Equals("GB")) and invoice.InvoiceDate < date.Parse("1/1/2021"):
    metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()#
    metaApi.AddHistoryEntry("Label added", "Label added for Brexit")
    metaApi.AddLabel("Brexit")
    break
  if supplier.CurrencyCode == 'GBP' and invoice.InvoiceDate < date.Parse("1/1/2021"):
    metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
    metaApi.AddHistoryEntry("Label added", "Label added for Brexit")
    metaApi.AddLabel("Brexit")
Change item number & description on lines with zero amount
Change items number & description on lines with zero amount so they connect automatically with a accompanying Exception Type:



#Author: GG
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: APIChangeInvoiceLinesWithoutAmount
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable
import System.Linq
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
metaAPI = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
#Check if the invoice object is null 
if invoice is null:
  return
#Check if the invoice invoice typ is PO Based
if(invoice.InvoiceType == "Medius.OrderbasedInvoice.Entities.OrderbasedInvoice"):
#If Invoice Line Amount = 0 change ItemNumber + Description
  for line in invoice.Lines:
    if line.Amount == 0:
      line.ItemNumber = 'ZeroAmountLine'
      line.ItemDescription = 'ZeroAmountLine'
      metaAPI.AddHistoryEntry("Zero Amount Lines","Invoice Line Amount was 0. Changed ItemNumber + Description")
Change all line amounts to negative on PO invoices if credit note
Currently,  Medius Capture only changes the VAT and Total Amounts to negative when selecting a PO invoice as Credit Note. All invoice lines remain untouched and this might remain positive while the total amounts of the invoice are send as negative. This API BR is a workaround for this omission and won’t be needed anymore after resolving  https://medius.atlassian.net/browse/PS-16355Can't find link .



#Name: APIChangeLineAmountsCredit
#Author: GG
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: This rule turns all invoice line amounts to negative on PO invoices if(invoice.Gross < 0)
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
#Check if we have a negative invoice line. If so, return
for line in invoice.Lines:
	if(line.Amount < 0):
		return
#Check if invoice total amount on the PO invoice is negative and then change amounts to negative
if(invoice.Gross < 0) and (not String.IsNullOrEmpty(invoice.OrderIdentifier)):
	for line in invoice.Lines:
		line.Amount = Math.Abs(line.Amount)*(-1)
        line.Quantity = Math.Abs(line.Quantity)*(-1)
EDIDocumentImportLookup - Find order number based on item number
This is a rule used to replace the order number on the incoming invoice with the actual order number based on item number. This is a workaround for our lacking support of multiple order identifiers https://medius.atlassian.net/browse/MFD-2086Can't find link 

This is a must have for our CargoWise customers (transport), the have identifiers like waybilll, container number, registration number that is for mapping it with the proper “purchase order”.

The customer sends in inactive item number that acts as extra order identifiers (FX or REST-API)

The rule replaces the order identifier on the incomming invoice with the actual order number if we have a unique hit (head and line)



#Author: Christian T
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: Does a lookup on the ordernumber on items and replace the order number on the invoice if needed
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
#Check if the invoice object is null
if invoice is null:
  return
#Check if the invoice invoice typ is PO Based
if(invoice.InvoiceType != "Medius.OrderbasedInvoice.Entities.OrderbasedInvoice"):
  return
api = GetAPI[of MasterDataBusinessRuleAPI]()
apiInvoice = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
for identifier in invoice.SupplierIdentifiers:
  supplier = api.GetSuppliersByIdentifierWithoutType(identifier.IdentifierValue).FirstOrDefault();
  if supplier != null:
    break
if supplier is null:
  return
#AddError("supplier.SupplierId:"+supplier.SupplierId)
#AddError("invoice.OrderIdentifier:"+invoice.OrderIdentifier) 
countOrderHitsOnHead = 0
ordersOnInvoice = api.GetPurchaseOrder(invoice.OrderIdentifier,supplier.SupplierId) 
if ordersOnInvoice is null: ## If we don't have a hit on the ordernumber that is scanned we need to check the items  
  ordernumbersFromItem = api.GetPurchaseOrdersByItem(supplier.SupplierId,invoice.OrderIdentifier)
  if ordernumbersFromItem is not null: 
    if ordernumbersFromItem.Count == 1:
      invoice.OrderIdentifier = ordernumbersFromItem.First().OrderIdentifier
    else:
      if ordernumbersFromItem.Count != 0:	
        commentOnHead = ""
        for ordernumberFromItem in ordernumbersFromItem:  
          if (ordernumberFromItem.CurrencyCode == invoice.CurrencyCode):
            tempOrderIdentifierHead = ordernumberFromItem.OrderIdentifier
            commentOnHead = commentOnHead + ordernumberFromItem.OrderIdentifier+". "
           	countOrderHitsOnHead++
if countOrderHitsOnHead == 1:
  invoice.OrderIdentifier = tempOrderIdentifierHead   
if countOrderHitsOnHead > 1:
  apiInvoice.AddComment("Multiple shipments/console found on head: " + commentOnHead)
  apiInvoice.AddLabel("Flera shipment/console")
# Lookin on lines
count = 1
for line in invoice.Lines:
  countOrderHitsOnLine = 0
  #Log.Error(line.OrderIdentifier)
  ordersOnInvoiceLine = api.GetPurchaseOrder(line.OrderIdentifier,supplier.SupplierId)
  if ordersOnInvoiceLine is null:
    ordernumbersOnLineFromItem = api.GetPurchaseOrdersByItem(supplier.SupplierId,line.OrderIdentifier)
    if ordernumbersOnLineFromItem is not null: 
      if ordernumbersOnLineFromItem.Count == 1:
        line.OrderIdentifier = ordernumbersOnLineFromItem.First().OrderIdentifier
        count++
      else:
      	if ordernumbersOnLineFromItem.Count != 0:
          commentOnLine = ""
          for ordernumberOnLineFromItem in ordernumbersOnLineFromItem:
            if (ordernumberOnLineFromItem.CurrencyCode == invoice.CurrencyCode):
              tempOrderIdentifierLine = ordernumberOnLineFromItem.OrderIdentifier
              commentOnLine = commentOnLine + ordernumberOnLineFromItem.OrderIdentifier+". "
              countOrderHitsOnLine++
          count++
  if countOrderHitsOnLine == 1:
    line.OrderIdentifier = tempOrderIdentifierLine  
  if countOrderHitsOnLine > 1:
    apiInvoice.AddComment("Multiple shipment/console found on line "+count +". "+commentOnLine)
    apiInvoice.AddLabel("Flera shipment/console")
 

Finnish payment reference (Viite) check
As implemented at Ahlsell.
Last digit is the control digit and you calculate it by running the 7 3 1 method on the rest of the numbers in reverse. (reference: https://docs.juston.com/en/jo_admin_setup_fin/)



#Check Viite payment reference
#Author Mikael Ivarsson
import System.Linq.Enumerable from System.Core
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
MetaAPI = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
inputValue = invoice.PaymentReference
blnEmpty = false
if(System.String.IsNullOrEmpty(inputValue)):
  blnEmpty = true
if(not blnEmpty):
  inputValue = inputValue.Replace(" ", "")
  inputValue = inputValue.Trim()
  isNumeric = System.Text.RegularExpressions.Regex.IsMatch(inputValue, "^[0-9]*$")
  controlDigit = System.Convert.ToInt16(inputValue.Last().ToString())
  isModCalcOk = false
  viiteToCheck = inputValue.Substring(0, inputValue.Length-1)
  sum = 0
  step = 1
  for item in viiteToCheck.Reverse():
    value = System.Convert.ToInt16(item.ToString())
    if step % 3 == 1:
      sum = sum + value * 7
    if step % 3 == 2:
      sum = sum + value * 3
    if step % 3 == 0:
      sum = sum + value * 1
    step++
  calcValue = 10 - (sum % 10)
  if(calcValue == System.Convert.ToInt16(controlDigit)):
    isModCalcOk = true
  if not isNumeric:
    AddError(string.Format("The Viite number is not numeric: {0}", inputValue))
  if(isModCalcOk == false):
    AddError(string.Format("The Viite number is not correct: {0}", inputValue))
 

Split header TAX tolerance fix for Scanned TAX amount
As implemented at Ewellix.
This rule recalculate the integration message, to send the scannes TAX amount, if it is within Split Tax Tolerance and Tax tolerance. In Mediusflow standard, the calculated TAX is sent in preliminary and the scanned tax is sent in final booking.



# Author: Pelle Theiland
# Name: API_ScannedSplitTaxWithinToleranceCopiedToTaxAmount
# Perspective: PreCreateIntegrationMessagePerspective
# Data object type: Medius.PurchaseToPay.Integrations.IntegrationSupplierInvoice
# Description: If only one TAX line is created and Scanned Tax is within tolerance from TaxTolerance, use Scanned tax
# In Mediusflow Administration/Company/<Company>/Expense and Orderbased/Tax/<Split Tax Tolerance AND Tax Tolerance>/<Value>
# Value used must be entered in this BR in if-statement
import System.Linq.Enumerable from System.Core
#Cast the integrationDocument to IntegrationSupplierInvoice
invoice = IntegrationDocument as Medius.PurchaseToPay.Integrations.IntegrationSupplierInvoice
#If more than 1 line exists, skip this API-BR
if invoice.TaxLines.Count > 1:
  return
for taxLine in invoice.TaxLines:
  if taxLine.Amount != invoice.TaxAmount and (taxLine.Amount - invoice.TaxAmount < 0.05) and (taxLine.Amount - invoice.TaxAmount > -0.05) : 
    taxLine.Amount = invoice.TaxAmount
    # On all line fix GrossAmount, so it looks OK in Final
    taxLine.GrossAmount = taxLine.NetAmount + taxLine.Amount
 

 

Split discount amount on header and apply discount proportionally to invoice lines, except freight and rounding
As implemented at Zollnergroup. Captured discount is not calculated on the invoice lines and need to be updated proportionally based on the line amount.

Discount amount is coming as an invoice line so it has to be taken from there and then remove that discount line. 

Rounding difference after calculation, if any,  is added to the last invoice line. 



#Author: Jan Wretner 2021-09-30
#Pespective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: Splits discount amount on header and applies discount proportionally to invoice lines, except freight and rounding
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System.Linq
import System.Text.RegularExpressions
metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
# Check if rule should apply for the invoice supplier
for identifier in invoice.SupplierIdentifiers:
  supplier = api.GetSuppliersByIdentifierWithoutType(identifier.IdentifierValue).FirstOrDefault();
  if supplier != null:
    break
if supplier is null:
  return
#Return if supplier has no discount configuration
if not supplier.CustomField_Boolean1 == true:
  return
# Return if invoice is not orderbased
if invoice.InvoiceType != "Medius.OrderbasedInvoice.Entities.OrderbasedInvoice":
  return
#counter, total number of rows.   
counter = 0
#counter2, total number of rows except freight or rounding.
counter2 = 0
counter = invoice.Lines.Count()
discountHeader = 0.00
#discount is enterred in CustomField_Numeric1
linesToRemove = []
for line in invoice.Lines:
    if line.ItemNumber.ToLower().Equals("discount"):
        discountHeader = System.Math.Round(line.Amount,2)
        invoice.CustomField_Numeric1 = discountHeader
        linesToRemove.Add(line)
for lineToRemove in linesToRemove:
    invoice.Lines.Remove(lineToRemove)
    counter--
if discountHeader == 0:
    return
# Check number of invoice lines without freight or rounding and get total sum of those lines.
lineTotalExceptFreightAndRounding = 0.00
for line in invoice.Lines:
    if not line.ItemDescription.ToLower().Contains("freight") and not line.ItemDescription.ToLower().Contains("round") or string.IsNullOrEmpty(line.ItemDescription):
        counter2++
        lineTotalExceptFreightAndRounding = System.Math.Round(lineTotalExceptFreightAndRounding + line.Amount,2)
#metaApi.AddHistoryEntry("Discount","Total number of lines except freight or rounding: " + counter2 + " Total rowsum: " + lineTotalExceptFreightAndRounding ) 
rowSum = 0.00
rowPercent = 0.00 
rowDiscountAmount = 0.00
newRowTotal = 0.00
# Split discount on all rows proportionally except freight and rounding lines
for line in invoice.Lines:
    if not line.ItemDescription.ToLower().Contains("freight") and not line.ItemDescription.ToLower().Contains("round") or string.IsNullOrEmpty(line.ItemDescription): 
        rowSum = line.Amount
        rowPercent = (rowSum / lineTotalExceptFreightAndRounding)
        rowDiscountAmount = (discountHeader * rowPercent)
        line.Amount = System.Math.Round(rowSum - rowDiscountAmount,2)
        newRowTotal += line.Amount
        #metaApi.AddHistoryEntry("Discount","Before discount: " + rowSum + " , Radbelopp efter split: " + line.Amount +  " , Discount proportionally percent: " + System.Math.Round(rowPercent,4) + " , Discount withdraw on this line: " + System.Math.Round(rowDiscountAmount,4))
metaApi.AddHistoryEntry("Discount"," Discount " + discountHeader + " splitted proportionally on invoice lines.")      
#Check if split has left a rounding difference to apply to last line
diff = System.Math.Round(lineTotalExceptFreightAndRounding - newRowTotal - discountHeader,2)
# If diff <> 0 add diff to last invoice line
if diff != 0:
    invoice.Lines[counter - 1].Amount = invoice.Lines[counter - 1].Amount + diff
    metaApi.AddHistoryEntry("Discount","Rounding diff " + System.Math.Round(diff,2) + " added on invoice line " + (counter))
Add Date to Account for designated suppliers
As implemented at Beacon Roofing

Excludes  Payment Request Documents 

 



#Author: Cliff Autin
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Date 03/01/2021
#Description: Concatenate MMDDYYYY to Account/Invoice number for certain suppliers (e.g. utility) 
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
if not (invoice.InvoiceType == 'Medius.ExpenseInvoice.Entities.PaymentRequest'):
  for identifier in invoice.SupplierIdentifiers:
    supplier = api.GetSuppliersByIdentifierWithoutType(identifier.IdentifierValue).FirstOrDefault();
    if supplier != null:
      break
  if supplier != null and invoice.InvoiceNumber.Contains('/'):
    UtilityVendor = supplier.CustomField_Boolean1
    if UtilityVendor == true:
      OriginalInvoiceNumber = invoice.InvoiceNumber
      slashCount = (OriginalInvoiceNumber.Length - OriginalInvoiceNumber.Replace('/',"").Length);
      ReplacedInvoiceNumber = OriginalInvoiceNumber.Substring(0, OriginalInvoiceNumber.LastIndexOf("/"))
      invoice.InvoiceNumber = ReplacedInvoiceNumber
      #  metaApi.AddHistoryEntry("DEBUG", ReplacedInvoiceNumber)
  if supplier != null:
    UtilityVendor = supplier.CustomField_Boolean1
    if UtilityVendor == true:
      metaApi.AddHistoryEntry("Utility Supplier", "Invoice number is changed")
      InvoiceDate = invoice.InvoiceDate
      NewInvoiceNumber = invoice.InvoiceNumber
      NewInvoiceNumber = String.Concat(NewInvoiceNumber, "/",invoice.InvoiceDate.ToString().Substring(0,2), invoice.InvoiceDate.ToString().Substring(3,2), invoice.InvoiceDate.ToString().Substring(6,4))
      invoice.InvoiceNumber = NewInvoiceNumber
Find profit center on PO Line custom field and add to corresponding freight coding lines on Dimension4
As implemented at KIK
Connected to an exception rule which assigns a value ‘Search’ to codingLine.Dimension4, which activates the rule.

Implemented for SAP where they configured the BADI to update the Profit Center based on material which populates POline.CustomField_Text1



#Author: Daniel Karlsson
#Date: 2022.01.19; updated 2/4/2022
#Perspective: PreCreateIntegrationMessagePerspective
#Operates on: Medius.Integrations.IntegrationDocument
#Description: If Dimension 4 is Search input Profit Center from PO line Custom Field
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common 
import System.Linq.Enumerable from System.Core
def Find_PO(PurchaseOrderNumber, api, invoice):
  for identifier in invoice.SupplierIdentifiers:
    for supplier in api.GetSuppliersByIdentifier(identifier.IdentifierType, identifier.IdentifierValue):
      order = api.GetPurchaseOrder(PurchaseOrderNumber, supplier.SupplierId)
      if (order != null):
        return order
  return null
def TrimProfitCenter(PC):
  if len (PC) <= 5:
    while PC[0] == '0':
      PC = PC.Substring(1)
    return PC
  PC = PC.Substring(len(PC)-5)
  while PC[0] == '0':
    PC = PC.Substring(1)
  return PC
def Find_FreightConnection(ItemLineConnection, Lines):
  for line in Lines:
    if line.LineNumber == ItemLineConnection:
      return line.CodingLineNumbers, line.PurchaseOrderLineNumber
  return null
def Find_PO_Line(FreightLineConnection, Lines):
  for line in Lines:
    if line.LineNumber == FreightLineConnection:
      return line.PurchaseOrderNumber, line.PurchaseOrderLineNumber
  return null
def Find_ProfitCenter(order, LineNumber):
  for OrderLine in order.PurchaseOrderLines:
    if OrderLine.LineNumber == LineNumber:
      ProfitCenter = OrderLine.CustomField_Text1
      return ProfitCenter
  return '10082'
api = GetAPI[of MasterDataBusinessRuleAPI]() 
metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
invoice = IntegrationDocument as Medius.PurchaseToPay.Integrations.IntegrationSupplierInvoice
if invoice.OriginalDocumentType == "EXPENSE":
  return
DefaultPC = '10082'    #Default value if Profit Center not found
ERPCode = 'PO Data'    #Change to PO_Coding for non SAP ERP
Condition = 'Search'   #Set value from Exception Rule.
CLtoPC = {}
CodingLineList = []
Search = false
for codingLine in invoice.CodingLines:
  if(codingLine.Dimensions.Dimension4 == Condition):
    Search = true
if Search == false:
  return
for codingLine in invoice.CodingLines:
  if ('535030' in codingLine.Dimensions.Dimension1) or ('Tax' in codingLine.Dimensions.Dimension1) or ('690000' in codingLine.Dimensions.Dimension1): #Make sure code is only run for item coding lines 
    continue
  if (codingLine.Dimensions.Dimension4 != Condition):
    ItemLineConnection = codingLine.POConnectionLineNumbers[0].ToString()
    for line in invoice.POConnectionLines:
      if line.LineNumber.ToString() == ItemLineConnection:
        #metaApi.AddHistoryEntry("CodingLineNumbers: ", line.CodingLineNumbers.ToString())
        POConnectionLineNumber = line.PurchaseOrderLineNumber.ToString()
        if len(line.CodingLineNumbers) < 1:
          FreightLineConnection = line.CodingLineNumbers[0].ToString()
          break
        FreightLineConnection = line.CodingLineNumbers[1].ToString()
        break
    metaApi.AddHistoryEntry("POConnectionLineNumber: ", POConnectionLineNumber)
    for line in invoice.POLines:
      if line.LineNumber.ToString() == POConnectionLineNumber:
        metaApi.AddHistoryEntry("POLine Match: ", POConnectionLineNumber)
        PONumber = line.PurchaseOrderNumber.ToString()
        POLineNumber = line.PurchaseOrderLineNumber.ToString()
        metaApi.AddHistoryEntry("Purchase Order Line: ", POLineNumber)
        break
    metaApi.AddHistoryEntry("Connection: ", PONumber)
    order = Find_PO(PONumber,api,invoice)
    ProfitCenter = Find_ProfitCenter(order, POLineNumber)
    metaApi.AddHistoryEntry("Profit Center Found: ", ProfitCenter)
    CLtoPC[FreightLineConnection] = TrimProfitCenter(ProfitCenter)
for codingLine in invoice.CodingLines:
  if(codingLine.Dimensions.Dimension4 == Condition):
    metaApi.AddHistoryEntry("Set Profit Center: ", CLtoPC[codingLine.CodingLineNumber.ToString()])
    codingLine.Dimensions.Dimension4 = CLtoPC[codingLine.CodingLineNumber.ToString()] or DefaultPC
Translate field value using lookup table
Uses DIMENSION values to create a translation table.  In this case, if a DIMENSION10 value is found matching the value 
in the Reference field, the Reference field value will be replaced with the Description of that DIMENSION10 value.

As implemented at Cineplex



#Author: Kerry Grant
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: Translates the Reference field value using a translation table created from values in 
#             Dimension10 at the specified Company Level
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
import String
DEBUG = true
BUSINESSRULE_NAME = 'TranslateReference Business Rule'
DIMENSION = 'Dimension10'
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
metaAPI = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
masterDataAPI = GetAPI[of MasterDataBusinessRuleAPI]()
if DEBUG:
  metaAPI.AddHistoryEntry(BUSINESSRULE_NAME, String.Format("Executing {0} API Business Rule.", BUSINESSRULE_NAME))
if invoice is null:
  return
originalReference = invoice.Reference
if (String.IsNullOrEmpty(originalReference)):
  metaAPI.AddHistoryEntry(BUSINESSRULE_NAME, "Reference field has no value and cannot be translated.")
  return
originalReference = originalReference.Trim().ToUpper()
dimension = api.GetDimensionValue(originalReference, DIMENSION)
if (dimension == null or String.IsNullOrEmpty(dimension.Description)):
  metaAPI.AddHistoryEntry(BUSINESSRULE_NAME, String.Format("No value was found for {0} in {1}.  Reference field was not changed.", originalReference, DIMENSION))
else:
  invoice.Reference = dimension.Description
  metaAPI.AddHistoryEntry(BUSINESSRULE_NAME, String.Format("Reference field changed from {0} to {1}", originalReference, invoice.Reference))
 

PO Header Discount Coding fix, Ax2009.
Implemented at united conveyor (UCC). Ax2009 calculates the discount after posted to ERP, so discount amounts must be removed from coding lines in Medius if discount not on PO lines.

 



#Author: Daniel Karlsson
#Perspective: PreCreateIntegrationMessagePerspective
#Operates on: Medius.Integrations.IntegrationDocument
#Description:Set discount coding lines to 0 if negative and corrects discount on other credit lines. 
#Solves mismatch between invoice journal posted amount and expected Net amount in Medius for Ax2009
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
def Find_PO(PurchaseOrderNumber, api, invoice):
  for identifier in invoice.SupplierIdentifiers:
    for supplier in api.GetSuppliersByIdentifier(identifier.IdentifierType, identifier.IdentifierValue):
      order = api.GetPurchaseOrder(PurchaseOrderNumber, supplier.SupplierId)
      if (order != null):
        return order
  return null
api = GetAPI[of MasterDataBusinessRuleAPI]()
metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
invoice = IntegrationDocument as Medius.PurchaseToPay.Integrations.IntegrationSupplierInvoice
if invoice.OriginalDocumentType == "EXPENSE":
  return
order = Find_PO(invoice.ImportedOrderIdentifier, api, invoice)
if order is null:
  return
PODiscount = order.CustomField_Numeric1 #Customization to import from Ax
if PODiscount == 0.00 or PODiscount is null:
  return
PODiscount = PODiscount/100
DiscountAmount = 0
for line in invoice.InvoiceLines:
  if string.IsNullOrEmpty(line.ItemDescription):
    continue
  elif 'discount' in line.ItemDescription.ToLower():
    DiscountAmount += line.Amount
if DiscountAmount == 0:
  return
for line in invoice.CodingLines:
  if line.Amount < 0 and line.Tag == 'ExceptionType':
    line.Amount = 0
  elif line.Amount < 0:
    line.Amount = (1+PODiscount)*line.Amount
Remove Posting line with 0 quantity on GR-line.
Implemented at ISK Biosciences (ibe). Removes connected GR-lines where there are no connected quantity.



#Author: Pelle Theiland
#Perspective: PreCreateIntegrationMessagePerspective
#Operates on: IntegrationSupplierInvoice
#Description: API_RemoveGRLineWithZeroQuantity / Remove Posting line with 0 quantity on GR-line
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
invoice = IntegrationDocument as Medius.PurchaseToPay.Integrations.IntegrationSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
#Check if the invoice object is null 
if invoice is null:
  return
#Check if the invoice invoice typ is PO Based
if invoice.OriginalDocumentType != "ORDER_BASED":
  return
linesToRemove = []
for line in invoice.POConnectionLines:
  if line.ConnectedQuantity == 0:
    linesToRemove.Add(line)
for lineToRemove in linesToRemove:
  invoice.POConnectionLines.Remove(lineToRemove)
Locate PO using any Order Identifier
Including Additional Order Identifier value(s)

 



#Name: Lookup_PO_by_any_OID
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: Find purchase order using any OrderIdentifier Value
#Author: Cliff Autin
import Medius.PurchaseToPay.Platform.RuleAPI.InvoiceReclassification from Medius.PurchaseToPay.Platform.Common
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
import String
import Medius.PurchaseToPay.Platform.RuleAPI.MasterDataBusinessRuleAPI from Medius.PurchaseToPay.Platform.Common
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api_MetaData = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
api = GetAPI[of MasterDataBusinessRuleAPI]()
metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
metaApi.AddHistoryEntry("BEG ", "Lookup_PO_by_any_OID")
if invoice.IsOrderbasedInvoice() != true:
  return
if invoice.InvoiceNumber.Substring(0,3) != 'CJA':
  metaApi.AddHistoryEntry("EXIT testinvoice ", "WinfieldDeviationDistributionReferenc")
  return
for identifier in invoice.SupplierIdentifiers:
  supplier = api.GetSuppliersByIdentifierWithoutType(identifier.IdentifierValue).FirstOrDefault();
  if supplier != null:
    break
if supplier == null:
  return
orderlist = api.GetPurchaseOrdersByAnyOrderIdentifier(invoice.OrderIdentifier, supplier.SupplierId)
if orderlist == null:
  metaApi.AddHistoryEntry("RET orderlist is null ", "Lookup_PO_by_any_OID")
  return
for order in orderlist:
  metaApi.AddHistoryEntry("order.OrderIdentifier ",''+order.OrderIdentifier)
  found_PO = order.OrderIdentifier
  break
if found_PO != null:
  metaApi.AddHistoryEntry("found_PO", found_PO)
else:  
  metaApi.AddHistoryEntry("No PO is found ", "")
metaApi.AddHistoryEntry("END ", "Lookup_PO_by_any_OID")
Search pattern in field and copy value to Order Identifier
Searches with RegEx for a specific pattern and copies the value into the Order identifier. Implemented at Promeister.
Can easily be tweaked since this one also checks for a custom boolean field.



#Author: Filip Engvall, Created: 2023-08-23
#Perspective: EDIDocumentImportLookup
#Operates on: EDISupplierInvoice
#Description: Searches for RegEx pattern in a field and copies the value into specified field
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MasterDataBusinessRuleAPI]()
MasterdataAPI = GetAPI[of MasterDataBusinessRuleAPI]()
#Check if the invoice object is null
if invoice is null:
  return
#Check so reference is not empty
if string.IsNullOrEmpty(invoice.Reference):
  return
for identifier in invoice.SupplierIdentifiers:
  supplier = MasterdataAPI.GetSuppliersByIdentifierWithoutType(identifier.IdentifierValue).FirstOrDefault();
  if supplier != null:
    break
#Checks so the supplier custom field for this API BR is set to true
if supplier.CustomField_Boolean1 == true:
  #Define RegEx pattern and define invoice reference
  pattern = "B[0-9][0-9][0-9][0-9][0-9][0-9][0-9]"
  #Fetch the reference and perform the regex matching
  reference = invoice.Reference
  match = System.Text.RegularExpressions.Regex.Match(reference, pattern)
  orderNo = match.Value
  #Perform some extra safety checks
  if not string.IsNullOrEmpty(orderNo):
      if (orderNo.Substring(0,1) == "B"):
        invoice.OrderIdentifier = orderNo
Remove lines on credit PO-invoices
Removes invoice lines on credit PO invoices



#Author: Filip Engvall
#Perspective: EDIDocumentImportLookup
#Operates on: EdiSupplierInvoice
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable
import System.Linq
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
if invoice is null:
  return
if(invoice.InvoiceType != "Medius.OrderbasedInvoice.Entities.OrderbasedInvoice"):
  return
if (invoice.Tax.HasValue):
  taxAmount = invoice.Tax
else:
  taxAmount = 0.00
if taxAmount != 0.00:
  amount = invoice.Gross - taxAmount
else:
  amount = invoice.Gross
if amount < 0.00:
  linesToRemove = []
  for line in invoice.Lines.ToList():
      linesToRemove.Add(line)
      if linesToRemove:
        for lineToRemove in linesToRemove.ToList():
          invoice.Lines.Remove(lineToRemove)
Update Tax Indicator 1 to VAT Code entered on Invoice
Applied on kpg - Necessary for vendors with different VAT Code than what’s entered on vendor




#Author: Filip Engvall
#Perspective: EdiDocumentImportLookup
#Operates on: EdiSupplierInvoice
#Description: Changes tax indicator on certain invoices
import Medius.PurchaseToPay.Platform.RuleAPI from Medius.PurchaseToPay.Platform.Common
import System.Linq.Enumerable from System.Core
import System
invoice = EdiDocument as Medius.PurchaseToPay.Integrations.DocumentImport.EdiSupplierInvoice
api = GetAPI[of MasterDataBusinessRuleAPI]()
metaApi = GetAPI[of Medius.Core.Platform.BusinessRuleEngine.API.MetadataBusinessRuleAPI]()
for identifier in invoice.SupplierIdentifiers:
  supplier = api.GetSuppliersByIdentifierWithoutType(identifier.IdentifierValue).FirstOrDefault();
  if supplier != null:
    break
if invoice is null:
  return
if (supplier.CustomField_Boolean1 == true):
  taxCode = invoice.CustomField_Text5
  if string.IsNullOrEmpty(taxCode):
    return
  else:
    taxGroupLookup = api.GetTaxGroup(taxCode)
    if taxGroupLookup is null:
      AddError("Incorrect VAT Code entered. Please adjust to a valid VAT Code in Custom Text Field 'VAT Code'.")
    else:
      invoice.TaxIndicator1 = taxGroupLookup.GroupName