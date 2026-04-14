# Vercel API Documentation

## Authentication
To authenticate with the Vercel API, you need to include a `Bearer` token in your requests.

### Curl Example
```bash
curl -H "Authorization: Bearer YOUR_TOKEN" https://api.vercel.com/v6/deployments
```

### JavaScript Example
```javascript
fetch('https://api.vercel.com/v6/deployments', {
  method: 'GET',
  headers: {
    'Authorization': 'Bearer YOUR_TOKEN'
  }
})
.then(response => response.json())
.then(data => console.log(data));
```

## Deployments Endpoint
### `GET /v6/deployments`
Fetches a list of deployments for a given project.

### Example Request
```bash
curl -H "Authorization: Bearer YOUR_TOKEN" https://api.vercel.com/v6/deployments
```

## Git Repositories Endpoint
### `GET /v1/integrations/search-repo`
Searches for Git repositories in your Vercel account.

### Example Request
```bash
curl -H "Authorization: Bearer YOUR_TOKEN" https://api.vercel.com/v1/integrations/search-repo?query=YOUR_QUERY
```