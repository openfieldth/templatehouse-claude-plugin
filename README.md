# TemplateHouse (템플릿하우스) for Claude

템플릿하우스(템하)는 대화로 홈페이지를 만드는 한국 홈페이지 제작 서비스입니다. Claude에게 원하는 홈페이지를 말하면 템플릿을 고르고, 문구와 사진을 바꾸고, 문의폼과 게시판을 연결해 인터넷에 공개할 수 있습니다. 만든 홈페이지는 템플릿하우스 에디터에서 직접 고칠 수도 있습니다.

TemplateHouse (Temha) is a website builder from Korea. Tell Claude what site you want, and it can start from a template, change text and photos, connect contact forms and boards, and publish the site. You can also edit the result yourself in the TemplateHouse editor.

템플릿하우스 계정과 해당 작업에 필요한 이용 권한이 있어야 합니다. 각 사용자는 자신의 계정으로 로그인합니다. A TemplateHouse account with access to these features is required.

## 연결하기

이 플러그인의 커넥터 화면에서 TemplateHouse를 연결하고, 열리는 템플릿하우스 화면에서 자신의 계정으로 로그인하면 바로 사용할 수 있습니다. 비밀번호를 채팅에 적을 필요는 없습니다.

Connect TemplateHouse from this plugin's connectors screen and sign in with your own TemplateHouse account. You never need to type a password in chat.

## What the server's tools can do (서버 도구가 하는 일)

This plugin connects to the online TemplateHouse service. Its tools act only on the projects and hosting sites the signed-in user can access.

- **Read:** list and open projects, pages, blocks, settings, templates, media, and deployment or domain status.
- **Create and change:** create projects, pages, and blocks; copy a template into a page; edit blocks, shared design styles (CSS), and page or project settings (including SEO and shared site code); restore a project from the trash.
- **Delete:** `delete_project` moves a project to the trash, where it is kept for 30 days. `delete_page` and `delete_block` permanently delete a page or a block; treat these deletions as not recoverable.
- **Send and upload:** `upload_image` and `upload_video` send a file to the user's TemplateHouse project. `get_images` and `get_videos` send search keywords to Unsplash and Pexels.
- **Publish:** `publish_to_hosting` and `request_hosting_deploy` upload the site to TemplateHouse hosting and make it, or its changes, visible on a public URL.
- **Hosting, forms, and domains:** `create_hosting` opens or connects a hosting site, `setup_gnuboard` connects a board, `setup_contact_form` sets where visitor inquiries are received, and `connect_domain` connects a custom domain to the site.
- **Access:** `start_hosting_login` starts the sign-in that lets this connector publish to the user's hosting account. The user completes it in the browser.
- **Payments:** none of the tools make payments or transfer money.

이 플러그인은 템플릿하우스(템하) 프로젝트·페이지·블록을 조회하고, 만들고, 고치고, **삭제**할 수 있습니다. 이미지·영상을 **올리고**, 사이트를 인터넷에 **공개**하며, 호스팅·게시판·문의폼·도메인을 연결할 수 있습니다. 프로젝트를 삭제하면 휴지통에 30일 동안 보관됩니다. 삭제된 페이지와 블록은 복구할 수 없습니다. 결제하거나 돈을 보내는 기능은 없습니다.

## Example prompts (예시 문장)

1. "내 템플릿하우스 프로젝트 목록을 보여줘." (Show my TemplateHouse projects.)
2. "치과 홈페이지를 새 프로젝트로 만들어줘." (Create a dental clinic website as a new project.)
3. "첫 페이지의 제목 문구만 바꾸고, 공개하기 전에 나에게 보여줘." (Change the headline on the first page and show me before publishing.)

## 정책

- 라이선스: https://temha.io/policy/license
- 개인정보처리방침: https://temha.io/policy/privacy
- 지원: https://temha.io/help/
- 소스: https://github.com/openfieldth/templatehouse-claude-plugin


## 데이터 처리 및 외부 서비스

로그인할 때 계정 식별 정보와 이용 권한을 조회하고, 연결 유지에 필요한 정보를 처리·저장합니다. 사용자의 비밀번호는 조회하거나 저장하지 않습니다. 프로젝트·페이지·블록 이름과 HTML, CSS, JavaScript 및 디자인 설정을 조회·저장하며, 콘텐츠에 포함된 개인정보도 처리될 수 있습니다.

이미지·영상 검색 시 템플릿하우스 서버는 검색 키워드를 Unsplash 및 Pexels로 전송합니다. 프로젝트·페이지·블록 콘텐츠 자체는 해당 서비스로 전송하지 않습니다.

저장한 프로젝트·페이지·블록 콘텐츠는 사용자가 수정·삭제할 때까지 보관될 수 있어 30일 이상 보관될 수 있습니다. 계정 연결 정보는 연결 해제·만료·탈퇴 시점까지 관련 정책에 따라 보관될 수 있습니다.

이 플러그인은 웹 제작자·디자이너·개발자를 위한 도구이며 18세 미만 사용자를 대상으로 하지 않습니다.
