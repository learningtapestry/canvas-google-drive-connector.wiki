LTI app for integrating Canvas with Google Drive files

## LTI app spec:

- Open Source (GPL v3)
- Following the LTI specification (http://www.imsglobal.org/activity/learning-tools-interoperability)
- Ruby app, probably in Sinatra or Rails
- Key Features:
    - [educator] link/embed gdrive files into course content
    - [student] send gdrive files as part of assignment
    
- configuration
    - `/config.xml` => [GET] return the cartridge XML config
    
- manage consumer key/secret
    - `/credentials/new` => [GET] shows a form button to generate the key/secret
        - option: Subdomain restriction (e.g. only allow Google logins from aps.edu)
        - option: Course nav folder - which Drive folder to load by default when first navigating to the app (OBS: that change per user, or not?)
        
    - `/credentials/` => [POST] create the key/secret and show a result page with both

- Launch URL => [POST] `/lti/course-navigation`

- Extensions:
    - assignment_selection =>  [POST] `/lti/assignment-selection` (type: ContentItemSelectionRequest)
    - course_navigation => [POST] `/lti/course-navigation` (same as launch url)
    - editor_button => [POST] `/lti/editor-selection` (type: ContentItemSelectionRequest)
        - icon url: `/assets/gdrive-icon`
        - modal frame 600x700
    - homework_submission => [POST] `/lti/homework-selection` (type: ContentItemSelectionRequest)
    - link_selection => [POST] `/lti/content-selection` (type: ContentItemSelectionRequest)
        - modal frame 600x700

- Embed iframe => [GET] `/lti/content-view/<id?>`

## Timeline

all estimates here (in parenthesis) are rough guesses, so we can have an overall picture.

- [x] ~read canvas docs and understand lti specs (8h)~
- [x] ~draft solution and estimate (4h)~
- [x] ~have a working local canvas instance (6h)~
- [x] ~configuration XML (2h)~
- [x] ~load lti app on canvas (2h)~
- [x] ~have a simple initial lti service for MVP (2h)~
- [x] ~have a root endpoint (1h)~
- [x] ~setup repo and bootstrap app (config linters, hooks, test suite, CI, etc) (4h)~
- [x] ~manage consumer key/secret (6h)~
- [x] ~auhtorize LTI requests (6h)~
- [x] ~handle launch url (2h)~
- [x] ~oauth with google (6h)~
- [x] ~render navigation frame (12h)~
- [x] ~editor button (6h)~
- [x] ~link file (4h)~
- [x] ~embed file (8h)~
- [x] handle assignments (8h)
- [x] ~tests (12h)~
- [ ] documentation (6h)
    
----

## Config

- Current `config.xml` (using `lti-gdrive` as my local dev hostname)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<cartridge_basiclti_link xmlns="http://www.imsglobal.org/xsd/imslticc_v1p0"
                         xmlns:blti="http://www.imsglobal.org/xsd/imsbasiclti_v1p0"
                         xmlns:lticm="http://www.imsglobal.org/xsd/imslticm_v1p0"
                         xmlns:lticp="http://www.imsglobal.org/xsd/imslticp_v1p0"
                         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                         xsi:schemaLocation="http://www.imsglobal.org/xsd/imslticc_v1p0 http://www.imsglobal.org/xsd/lti/ltiv1p0/imslticc_v1p0.xsd http://www.imsglobal.org/xsd/imsbasiclti_v1p0 http://www.imsglobal.org/xsd/lti/ltiv1p0/imsbasiclti_v1p0p1.xsd http://www.imsglobal.org/xsd/imslticm_v1p0 http://www.imsglobal.org/xsd/lti/ltiv1p0/imslticm_v1p0.xsd http://www.imsglobal.org/xsd/imslticp_v1p0 http://www.imsglobal.org/xsd/lti/ltiv1p0/imslticp_v1p0.xsd">
  <blti:title>Google Drive</blti:title>
  <blti:description>Google Drive integration for Canvas</blti:description>
  <blti:launch_url>http://lti-gdrive:3000/lti/course-navigation</blti:launch_url>
  <blti:icon>http://lti-gdrive:3000/assets/gdrive_icon.png</blti:icon>
  <blti:custom>
    <lticm:property name="account_id">$Canvas.account.id</lticm:property>
    <lticm:property name="assignment_title">$Canvas.assignment.title</lticm:property>
    <lticm:property name="base_url">$Canvas.api.baseUrl</lticm:property>
    <lticm:property name="domain">$Canvas.api.domain</lticm:property>
    <lticm:property name="group_context_ids">$Canvas.group.contextIds</lticm:property>
    <lticm:property name="masquerading_user_id">$Canvas.masqueradingUser.userId</lticm:property>
    <lticm:property name="membership_service_url">$ToolProxyBinding.memberships.url</lticm:property>
    <lticm:property name="previous_context_ids">$Canvas.course.previousContextIds</lticm:property>
    <lticm:property name="previous_context_ids_recursive">$Canvas.course.previousContextIds.recursive</lticm:property>
    <lticm:property name="time_zone">$Person.address.timezone</lticm:property>
    <lticm:property name="user_id">$Canvas.user.id</lticm:property>
  </blti:custom>
  <blti:extensions platform="canvas.instructure.com">
    <lticm:options name="assignment_selection">
      <lticm:property name="message_type">ContentItemSelectionRequest</lticm:property>
      <lticm:property name="text">Google Docs Cloud Assignment</lticm:property>
      <lticm:property name="url">http://lti-gdrive:3000/lti/assignment-selection</lticm:property>
    </lticm:options>
    <lticm:options name="course_navigation">
      <lticm:property name="text">Google Drive</lticm:property>
      <lticm:property name="url">http://lti-gdrive:3000/lti/course-navigation</lticm:property>
    </lticm:options>
    <lticm:property name="domain">lti-gdrive:3000</lticm:property>
    <lticm:options name="editor_button">
      <lticm:property name="icon_url">http://lti-gdrive:3000/assets/gdrive_icon.png</lticm:property>
      <lticm:property name="message_type">ContentItemSelectionRequest</lticm:property>
      <lticm:property name="selection_height">600</lticm:property>
      <lticm:property name="selection_width">700</lticm:property>
      <lticm:property name="url">http://lti-gdrive:3000/lti/editor-selection</lticm:property>
    </lticm:options>
    <lticm:options name="homework_submission">
      <lticm:property name="canvas_icon_class">icon-lti</lticm:property>
      <lticm:property name="icon_url">http://lti-gdrive:3000/assets/gdrive_icon.png</lticm:property>
      <lticm:property name="message_type">ContentItemSelectionRequest</lticm:property>
      <lticm:property name="text">Google Drive</lticm:property>
      <lticm:property name="url">http://lti-gdrive:3000/lti/homework-selection</lticm:property>
    </lticm:options>
    <lticm:options name="link_selection">
      <lticm:property name="enabled">true</lticm:property>
      <lticm:property name="message_type">ContentItemSelectionRequest</lticm:property>
      <lticm:property name="selection_height">600</lticm:property>
      <lticm:property name="selection_width">700</lticm:property>
      <lticm:property name="text">Google Drive</lticm:property>
      <lticm:property name="url">http://lti-gdrive:3000/lti/content-selection</lticm:property>
    </lticm:options>
  </blti:extensions>
</cartridge_basiclti_link>
```

    
## Useful info

- LTI guidelines: https://www.eduappcenter.com/docs/basics/building_an_lti_app

- Canvas API and development: 
    - http://instructure.github.io/
    - https://github.com/instructure/canvas-lms
    - https://canvas.instructure.com/doc/api/file.tools_intro.html 
    
- current Google integration: https://community.canvaslms.com/docs/DOC-8732-canvas-release-google-apps-lti#jive_content_id_Google_Drive_Web_Service

- config samples: https://canvas.instructure.com/doc/api/file.tools_xml.html

- https://canvas.instructure.com/doc/api/file.content_item.html
- https://canvas.instructure.com/doc/api/file.homework_submission_tools.html

