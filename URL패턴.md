


Domain/Entity | URL | Method | 로그인 여부 | 기능 | 비고
-- | -- | -- | -- | -- | --
User | /api/join | POST | X | 회원가입 |  
User | /api/login | POST | X | 로그인 |  
User | /login/api/users | GET | O | 마이페이지 |  
User | /login/api/users | PATCH | O | 유저 수정 및 비활성 |
User | /api/gen | POST | X | 토큰 재발급 |
User | /api/users/{encodePath:String} | GET | X | 이미지 조회 |
Board | /api/boards | GET | X | 게시물 리스트 |  
Board | /api/boards/{boardIdx:long} | GET | O | 게시물 조회 |  
Board | /login/api/boards | POST | O | 게시물 등록 |  
Board | /login/api/boards/{boardIdx:long} | PATCH | O | 게시물 수정 및 비활성 |  
BoardReply | /login/api/boards/{boardIdx:long} | GET | O | 댓글 리스트 |  
BoardReply | /login/api/boards/{boardIdx:long}/replys | POST | O | 댓글 등록 |  
BoardReply | /login/api/boards/{boardIdx:long}/replys/{boardReplyIdx:long} | PUT | O | 댓글 수정 |  
BoardReply | /login/api/boards/{boardIdx:long}/replys/{boardReplyIdx:long} | DELETE | O | 댓글 삭제 |  
Club | /login/api/clubs | GET | O | 클럽 리스트 |  
Club | /login/api/clubs/{clubIdx:long} | GET | O | 클럽 조회 | 클럽에 가입된 인원,클럽에 가입 신청을 한 인원을 분리하여 보여 주어야됨.
Club | /login/api/clubs | POST | O | 클럽 창설 |  
Club | /login/api/clubs/{clubIdx:long} | PATCH | O | 클럽 수정 및 비활성 |  
Club | /login/api/clubs/{clubIdx:long} | GET | O | 클럽 조회 |  
Club | /login/api/clubs/{clubIdx:long}/join | GET | O | 클럽 가입 인원 조회 및 가입 요청 현황 조회 | 두 내용을 분리할 수 있음
Club | /login/api/clubs/{clubIdx:long}/join | POST | O | 클럽 가입 |  
Club | /login/api/clubs/{clubIdx:long}/join | PATCH | O | 클럽 탈퇴 |  
ClubBoard | /login/api/clubs/{clubIdx:long}/boards | GET | O | 클럽 게시물 리스트 |  
ClubBoard | /login/api/clubs/{clubIdx:long}/boards | POST | O | 클럽 게시물 등록 |  
ClubBoard | /login/api/clubs/{clubIdx:long}/boards/{clubBoardIdx:long} | PATCH | O | 클럽 게시물 등록 및 비활성 |  
ClubBoardReply | /login/api/clubs/{clubIdx:long}/boards/{clubBoardIdx:long} | GET | O | 클럽 게시물 댓글 리스트 |  
ClubBoardReply | /login/api/clubs/{clubIdx:long}/boards/{clubBoardIdx:long}/replys | POST | O | 클럽 게시물 댓글 등록 |  
ClubBoardReply | /login/api/clubs/{clubIdx:long}/boards/{clubBoardIdx:long}/replys/{clubBoardReplyIdx:long} | PUT | O | 클럽 게시물 댓글 수정 |  
ClubBoardReply | /login/api/clubs/{clubIdx:long}/boards/{clubBoardIdx:long}/replys/{clubBoardReplyIdx:long} | DELETE | O | 클렙 게시물 댓글 삭제 |  
Match | /api/matchs | POST | X | 비로그인 매칭 |  
Match | /login/api/users/{userIdx:long}/matchs | GET | O | 마이페이지 매칭 히스토리 |  
Match | /login/api/users/{userIdx:long}/matchs | POST | O | 매칭 등록 |  
Match | /login/api/users/{userIdx:long}/matchs/{matchIdx:long} | PATCH | O | 매칭 수정 및 삭제 |  
Game | /login/api/games/{matchIdx:long} | GET | O | 게임 조회 |  
Game | /login/api/games/ | POST | O | 게임 등록 |  
Game | /login/api/games/ | PATCH | O | 점수 입력 OR 수정 |  
Game | /login/api/games/{gameIdx:long} | DELETE | O | 게임 삭제 |

