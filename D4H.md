## Description
RT+ is able to access the data stored in D4H Team Manager via the D4H API.

## Access Tokens
The D4H API uses token based authentication with two types of tokens: Personal Access Tokens and Standard UA Access Tokens.
See: https://api.team-manager.us.d4h.com/v3/docs#section/Introduction/Getting-Authenticated

RT+ currently uses personal access tokens because it was easier to implement than Standard UA access tokens.
Personal access tokens require the user to create their own token (https://myaccount.ap.d4h.com/tokens) and paste it into RT+.

## Security constraints
To respect the security concerns around personal access tokens, they are never transmitted to the RT+ servers. The Access tokens are stored locally on the user's device.
All communication with the D4H API is done from the user's browser.