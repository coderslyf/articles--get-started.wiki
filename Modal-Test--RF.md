
*** Settings ***
Library		Selenium2Library

*** VARIABLES ***
${BROWSER}	firefox
${loggedinPageUrl}		http://qat5.q.pers.state.or.us/Clarety/SANavigator.do?event=R_GO
${loginUrl}    https://www.w3schools.com/bootstrap/bootstrap_modal.asp

*** Test Cases ***
Basic Successful FetchUrl
    Test Begin    ${loginUrl}
    click element    xpath=.//*[@id='main']/button
    click button    xpath=.//*[@id='myModal']/div/div/div[3]/button

*** Keywords ***
Test Begin
	[Arguments]     ${url}
	Open Browser    ${url}

