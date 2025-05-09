 
High Priority – Needed for OMG meeting in March
 
ProjectService 

createProject 
POST /projects 
getProjects 
GET /projects 
getProjectById 
GET /projects/{projectId} 


ElementNavigationService 
getElements 
GET/projects/{projectId}/commits/{commitId}/elements 
getElementById 
GET /projects/{projectId}/commits/{commitId}/elements/{elementId} 
getRootElements
GET /projects/{projectId}/commits/{commitId}/roots 


ProjectDataVersioningService
getCommits
GET /projects/{projectId}/commits 
getCommitById
GET /projects/{projectId}/commits/{commitId} 
createCommit
POST /projects/{projectId}/commit  [Only on default branch]
getBranchById
GET /projects/{projectId}/branches/{branchId} [Only for default branch]
 
 
Medium Priority – Target June (but if any are easy, implement in March)
 
ProjectService 

updateProject 
PUT /projects/{projectId} 
deleteProject
DELETE /projects/{projectId} 


ElementNavigationService 

getRelationshipsByRelatedElement 
GET /projects/{projectId}/commits/{commitId}/elements/{relatedElementId}/ relationships 


ProjectDataVersioningService

getCommitChange
GET /projects/{projectId}/commits/{commitId}/changes 
getCommitChangeById
GET /projects/{projectId}/commits/{commitId}/changes/{changeId} 
getTags
GET /projects/{projectId}/tags 
getTagById
GET /projects/{projectId}/tags/{tagId} 
createTag
POST /projects/{projectId}/tags 
deleteTag
DELETE /projects/{projectId}/tags/{tagId} 
 
 
Low Priority – Target September
 
ProjectDataVersioningService

createCommit
POST /projects/{projectId}/commit?branchId={branchId}
getBranches
GET /projects/{projectId}/branches 
getBranchById
GET /projects/{projectId}/branches/{branchId} 
createBranch
POST /projects/{projectId}/branches 
deleteBranch
DELETE /projects/{projectId}/branches/{branchId} 


QueryService

getQueries
GET /projects/{projectId}/queries 
getQueryById
GET /projects/{projectId}/queries/{queryId} 
createQuery
POST /projects/{projectId}/queries 
updateQuery
PUT /projects/{projectId}/queries/{queryId} 
deleteQuery
DELETE /projects/{projectId}/queries/{queryId} 
executeQueryById
GET /projects/{projectId}/queries/{queryId}/results 
executeQuery
GET /projects/{projectId}/query-results POST /projects/{projectId}/query-results
 
 
Longer Term – Potentially after September
 
ElementNavigationService 

getProjectUsageForElement
GET /projects/{projectId}/commits/{commitId}/elements/{elementId}/projectUsage


ProjectDataVersioningService

mergeIntoBranch
POST /projects/{projectId}/branches/{targetBranchId}/merge 
diffCommits
GET /projects/{projectId}/commits/{compareCommitId}/diff 


ExternalRelationshipService

- Support for ExternalRelationship Data in the repository


ProjectUsageService

- Support for ProjectUsage Data in the repository
- Support excluding used projects when getting elements
