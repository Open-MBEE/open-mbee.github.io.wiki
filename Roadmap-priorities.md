<head></head><p class="MsoNormal" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-stroke-width: 0px; text-decoration: none; margin: 0in; font-size: 16.959999px; font-family: Aptos, sans-serif; caret-color: rgb(33, 33, 33); color: rgb(33, 33, 33); -webkit-text-size-adjust: 106%;"><i>High Priority – Needed for OMG meeting in March</i></p><p class="MsoNormal" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-stroke-width: 0px; text-decoration: none; margin: 0in; font-size: 16.959999px; font-family: Aptos, sans-serif; caret-color: rgb(33, 33, 33); color: rgb(33, 33, 33); -webkit-text-size-adjust: 106%;"><span style="font-size: 11pt;"> </span></p>
ProjectService |  
-- | --
createProject | POST /projects
getProjects | GET /projects
getProjectById | GET /projects/{projectId}
  |  
ElementNavigationService
getElements | GET/projects/{projectId}/commits/{commitId}/elements
getElementById | GET /projects/{projectId}/commits/{commitId}/elements/{elementId}
getRootElements | GET /projects/{projectId}/commits/{commitId}/roots
  |  
ProjectDataVersioningService
getCommits | GET /projects/{projectId}/commits
getCommitById | GET /projects/{projectId}/commits/{commitId}
createCommit | POST /projects/{projectId}/commit  [Only on default branch]
getBranchById | GET /projects/{projectId}/branches/{branchId} [Only for default branch]

