##Index
1. [Unit tests](https://github.com/rosariomgomez/tradyfit/wiki/Testing-strategy#unit-tests)
2. Integration tests
3. Functional tests

### Unit tests
Test methods in isolation. Mock any external call to other methods.  

__Some notes on making mocks work:__
- When mocking an imported method inside the function in test, the import in the test should be made in the same way it is made in the code.  
__Example:__  
In the ``facebook_authorized()`` method from the view ``app/auth/views.py``, there's a call to the method ``helpers.save_avatar()``. The import is made by calling ``from app.main import helpers``.  
Then, in the test function ``test_login_user_fb_auth(self)`` inside the file ``tests/unit/auth/test_auth_views.py``, the import is made in the same way and we can patch the save_avatar method by doing: ``with patch.object(helpers, 'save_avatar', mock_save_avatar):``   

- To ensure a mock is being called, you can make use of the built in instance method from the Mock class ``assert_called_with()``. Example: ``mock_save_avatar.assert_called_with('http://test-image.png')``