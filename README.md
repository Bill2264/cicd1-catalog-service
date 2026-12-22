1.
@Mockito simulates repository
@Mockito simulates Service
2.
One is for product repository and the other is for category repository.
the repositories are based on different models.
3.
It would not be sufficient as minimum-price still returns an empty list when no Products that fit the criteria and would still give HTTP 200 assertion.
4.
It verifies save is never called as if it was, it would mean data would still be saved to the repository, even with invalid category id, which would go against the purpose of the check.
5.
No