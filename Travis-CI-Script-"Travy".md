## Travy
A small flask script which connects to a Travis CI project, checking for the state of the various build stages of our project. If tests fail, the service automatically parses the error logs giving the failing test name as well as the reason it failed.

#### Example
```
{
  "reason": "org.mockito.exceptions.base.MockitoException at KtTest.kt:98", 
  "test": "KtUnitTests > firebaseVisionAdapterFindBestWhenAssortedOrder FAILED"
}
```

## Code
- [Flask Server](https://github.com/ramzouza/Simple-Camera/blob/dev/travy/main.py)
- [Travis CI Parser 'Travy'](https://github.com/ramzouza/Simple-Camera/blob/dev/travy/travy.py)

## Images of Service in action
https://imgur.com/a/3AI0X9n

## Travy Set up
```
>>> cd travy
>>> python3 main.py
Running on http://0.0.0.0:5003/
```

## Example of Passing Build
```
{
  "@href": "/build/109195494", 
  "commit": {
    "@representation": "minimal", 
    "@type": "commit", 
    "committed_at": "2019-04-22T21:45:29Z", 
    "compare_url": "https://github.com/ramzouza/Simple-Camera/compare/5d79aa9d5a50...5e2722378bf9", 
    "id": 192548275, 
    "message": "Updated UI test for QR Code Scanner. #45", 
    "ref": "refs/heads/dev", 
    "sha": "5e2722378bf9aa573a3c3d26f07fa634666851cc"
  }, 
  "created_by": {
    "@href": "/user/1235488", 
    "@representation": "minimal", 
    "@type": "user", 
    "id": ---, 
    "login": "---"
  }, 
  "logs": {
    "Build": {
      "@type": "message", 
      "message": "Stage passed."
    }, 
    "Lint": {
      "@type": "message", 
      "message": "Stage passed."
    }, 
    "Test": {
      "@type": "message", 
      "message": "Stage passed."
    }
  }
}
```

## Example of multiple Test failing on build
```
{
  "@href": "/build/105784318", 
  "commit": {
    "@representation": "minimal", 
    "@type": "commit", 
    "committed_at": "2019-03-26T04:54:25Z", 
    "compare_url": "https://github.com/ramzouza/Simple-Camera/compare/fece26345bab...d8fc4486e407", 
    "id": 184127715, 
    "message": "Added UI testing for the image filter lens #26.", 
    "ref": "refs/heads/dev", 
    "sha": "d8fc4486e40714f42b850a70ebe3e07b3278a484"
  }, 
  "created_by": {
    "@href": "/user/1235488", 
    "@representation": "minimal", 
    "@type": "user", 
    "id": ---, 
    "login": "---"
  }, 
  "logs": {
    "Build": {
      "@type": "message", 
      "message": "Stage passed."
    }, 
    "Lint": {
      "@type": "message", 
      "message": "Stage passed."
    }, 
    "Test": [
      {
        "reason": "org.mockito.exceptions.base.MockitoException at KtTest.kt:98", 
        "test": "KtUnitTests > firebaseVisionAdapterFindBestWhenAssortedOrder FAILED"
      }, 
      {
        "reason": "org.mockito.exceptions.base.MockitoException at KtTest.kt:118", 
        "test": "KtUnitTests > firebaseVisionAdapterFindBestWhenOneElement FAILED"
      }, 
      {
        "reason": "org.mockito.exceptions.base.MockitoException at KtTest.kt:132", 
        "test": "KtUnitTests > firebaseVisionAdapterFindBestWhenEmpty FAILED"
      }, 
      {
        "reason": "org.mockito.exceptions.base.MockitoException at KtTest.kt:88", 
        "test": "KtUnitTests > knowledgeGraphQueryTest FAILED"
      }
    ]
  }
}
```
