# Django Auth Token

For this first setup enviroment for project
Install django restFramework with Jwt Token

```
pip install djangorestframework-simplejwt
```

## Project Configuration

- In this you have to edit in project setting file and paste this lines:

```
INSTALLED_APPS = [
    ...
    'rest_framework',
    'rest_framework_simplejwt',
    ...
]
```

- Add this configuration on setting page

```
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': (
        'rest_framework_simplejwt.authentication.JWTAuthentication',
    )
}
```

- Add this code on project Urls.py page, include routes for simple jwt's Tokens

```
from rest_framework_simplejwt.views import (
    TokenObtainPairView,
    TokenRefreshView,
)

urlpatterns = [
    ...
    path('api/token/', TokenObtainPairView.as_view(), name='token_obtain_pair'),
    path('api/token/refresh/', TokenRefreshView.as_view(), name='token_refresh'),
    ...
]
```

### Add Token in User Login

For this we have created myapp project.

#### App Configuration

8 Create serializers.py file and add this code

```
from rest_framework import serializers
from django.contrib.auth.models import User

class UserSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ['id', 'username', 'email']

class RegisterSerializer(serializers.ModelSerializer):
    password = serializers.CharField(write_only=True)

    class Meta:
        model = User
        fields = ['username', 'email', 'password']

    def create(self, validated_data):
        user = User.objects.create_user(
            username=validated_data['username'],
            email=validated_data['email'],
            password=validated_data['password']
        )
        return user

class LoginSerializer(serializers.Serializer):
    username = serializers.CharField(required=True)
    password = serializers.CharField(required=True, write_only=True)
```

- Now we have to create the API's for user registration and

```
from django.shortcuts import render
from rest_framework import generics
from rest_framework.permissions import AllowAny, IsAuthenticated
from rest_framework.views import APIView
from django.contrib.auth.models import User
from .serializers import UserSerializer, RegisterSerializer, LoginSerializer
from rest_framework.response import Response
from rest_framework_simplejwt.tokens import RefreshToken
from django.contrib.auth import authenticate

class RegisterView(generics.CreateAPIView):
    queryset = User.objects.all()
    permission_classes = (AllowAny,)
    serializer_class = RegisterSerializer

class LoginView(generics.GenericAPIView):
    serializer_class = LoginSerializer

    def post(self, request, *args, **kwargs):
        username = request.data.get('username')
        password = request.data.get('password')
        user = authenticate(username=username, password=password)
        if user is not None:
            refresh = RefreshToken.for_user(user)
            user_serializer = UserSerializer(user)
            return Response({
                'user': user_serializer.data,
                'refresh': str(refresh),
                'access': str(refresh.access_token),
            })
        else:
            return Response({'error': 'Invalid Credentials'}, status=401)

class DashboardView(APIView):
    permission_classes = [IsAuthenticated]

    def get(self, request):
        user = request.user
        user_serializer = UserSerializer(user)
        return Response({"message": "Welcome to the dashboard!", "user": user_serializer.data}, status=200)
```

#### generics:

In DRF generics uses beacause they provide prebuild, reusable views for common patterns for Curd Oprations. This reduces Boilerplate code.

#### AllowAny:

In DRF, permissions control who is allowed to access an endpoint.

- Means everyone can access the view:
  Authenticated users
  Non-authenticated users (guests)

#### IsAuthenticated:

Means only logged-in users can access the view. If a request does not include a valid token/session, it will return 401 Unauthorized.

## Note

When you call api with Token the header is like

```
Authorization: Bearer <your_access_token>
```

### Project Urls Code

```
from django.contrib import admin
from django.urls import path
from rest_framework_simplejwt.views import (
    TokenObtainPairView,
    TokenRefreshView,
)
from myapp.views import  RegisterView, LoginView, DashboardView

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/auth/register/', RegisterView.as_view(), name='register'),
    path('api/auth/login/', LoginView.as_view(), name='login'),
    path('api/dashboard/', DashboardView.as_view(), name='dashboard'),
    path('api/token/', TokenObtainPairView.as_view(), name='token_obtain_pair'),
    path('api/token/refresh/', TokenRefreshView.as_view(), name='token_refresh'),
]

```

### Refresh Token
This is work if your access token expire, to update access Token you need to call this api "/api/token/refresh/" that defined default by jwt. That is Post method api with Body data carry refresh token like:
```
Post http://127.0.0.1:8000/api/token/refresh/
Body: {
  "refresh": "<refresh Token>"
}
```
> Note: No authorization is required for this API.
