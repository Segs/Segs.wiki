Adding a new internal message type

1. Is it one way message?  T 2:  F: 6
2. define evMessageName enum entry
3. define MessageNameData to store the message contents
4. add ONE_WAY_MESSAGE(MessageName)
5. goto END
6. define evMessageNameRequest, evMessageNameResponse enum entries
7. define MessageNameRequestData to store the request contents and MessageNameResponseData to store the response
8. add TWO_WAY_MESSAGE(MessageName)
END