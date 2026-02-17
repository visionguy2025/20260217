##### **PROJECT DETAILS** #####
    Title: Untitled Social Media App
    Started: 2026/02/17


##### **TECH STACK** #####
    Database: MS SQL


##### **FILE STRUCTURE** #####
    backend/
        |_ Business/
        |    |_ Profiles/
        |    |    |_ PostMapper.cs
        |    |    |_ CommentMapper.cs
        |    |    |_ FriendRequestMapper.cs
        |    |    |_ FriendshipMapper.cs
        |    |    |_ MessageMapper.cs
        |    |    |_ ReactionMapper.cs
        |    |    |_ NotificationMapper.cs
        |    |    |_ ProfileMapper.cs
        |    |    |_ TagMapper.cs
        |    |_ Services/
        |    |    |_ Abstract/
        |    |    |    |_ IPostService.cs
        |    |    |    |_ ICommentService.cs
        |    |    |    |_ IFriendRequestService.cs
        |    |    |    |_ IFriendshipService.cs
        |    |    |    |_ IMessageService.cs
        |    |    |    |_ IReactionService.cs
        |    |    |    |_ INotificationService.cs
        |    |    |    |_ IProfileService.cs
        |    |    |    |_ ITagService.cs
        |    |    |_ Concrete/
        |    |         |_ PostService.cs
        |    |         |_ CommentService.cs
        |    |         |_ FriendRequestService.cs
        |    |         |_ FriendshipService.cs
        |    |         |_ MessageService.cs
        |    |         |_ ReactionService.cs
        |    |         |_ NotificationService.cs
        |    |         |_ ProfileService.cs
        |    |         |_ TagService.cs
        |    |_ Utilities/
        |    |    |_ Constants/
        |    |         |_ ExceptionMessages.cs
        |    |_ Validators/
        |    |    |_ Post/
        |    |    |    |_ PostCreateDtoValidations.cs
        |    |    |    |_ PostResponseDtoValidations.cs
        |    |    |    |_ PostUpdateDtoValidations.cs
        |    |    |_ Comment/
        |    |    |    |_ CommentCreateDtoValidations.cs
        |    |    |    |_ CommentResponseDtoValidations.cs
        |    |    |    |_ CommentUpdateDtoValidations.cs
        |    |    |_ FriendRequest/
        |    |    |    |_ FriendRequestCreateDtoValidations.cs
        |    |    |    |_ FriendRequestResponseDtoValidations.cs
        |    |    |    |_ FriendRequestUpdateDtoValidations.cs
        |    |    |_ Friendship/
        |    |    |    |_ FriendshipCreateDtoValidations.cs
        |    |    |    |_ FriendshipResponseDtoValidations.cs
        |    |    |    |_ FriendshipUpdateDtoValidations.cs
        |    |    |_ Message/
        |    |    |    |_ MessageCreateDtoValidations.cs
        |    |    |    |_ MessageResponseDtoValidations.cs
        |    |    |    |_ MessageUpdateDtoValidations.cs
        |    |    |_ Reaction/
        |    |    |    |_ ReactionCreateDtoValidations.cs
        |    |    |    |_ ReactionResponseDtoValidations.cs
        |    |    |    |_ ReactionUpdateDtoValidations.cs
        |    |    |_ Notification/
        |    |    |    |_ NotificationCreateDtoValidations.cs
        |    |    |    |_ NotificationResponseDtoValidations.cs
        |    |    |    |_ NotificationUpdateDtoValidations.cs
        |    |    |_ Profile/
        |    |    |    |_ ProfileCreateDtoValidations.cs
        |    |    |    |_ ProfileResponseDtoValidations.cs
        |    |    |    |_ ProfileUpdateDtoValidations.cs
        |    |    |_ Tag/
        |    |         |_ TagCreateDtoValidations.cs
        |    |         |_ TagResponseDtoValidations.cs
        |    |         |_ TagUpdateDtoValidations.cs
        |    |_ ConfigurationServices.cs
        |_ Core/
        |    |_ DataAccessLayer/
        |    |    |_ Repositories/
        |    |         |_ Abstract/
        |    |         |    |_ IRepository.cs
        |    |         |_ Concrete/
        |    |              |_ EntityFrameworkCore/
        |    |                   |_ EFCRepository.cs
        |    |_ Entities/
        |    |    |_ Abstract/
        |    |         |_ IEntity.cs
        |    |_ Utilities/
        |    |    |_ Exceptions/
        |    |    |    |_ UntitledCustomException.cs
        |    |    |_ Result/
        |    |         |_ Abstract/
        |    |         |    |_ IDataResult.cs
        |    |         |    |_ IResult.cs
        |    |         |_ Concrete/
        |    |              |_ DataResult.cs
        |    |              |_ ErrorDataResult.cs
        |    |              |_ ErrorResult.cs
        |    |              |_ Result.cs
        |    |              |_ SuccessDataResult.cs
        |    |              |_ SuccessResult.cs
        |    |_ ConfigurationServices.cs
        |_ DataAccessLayer/
        |    |_ Configurations/
        |    |    |_ PostConfigurations.cs
        |    |    |_ CommentConfigurations.cs
        |    |    |_ FriendRequestConfigurations.cs
        |    |    |_ FriendshipConfigurations.cs
        |    |    |_ MessageConfigurations.cs
        |    |    |_ ReactionConfigurations.cs
        |    |    |_ NotificationConfigurations.cs
        |    |    |_ ProfileConfigurations.cs
        |    |    |_ TagConfigurations.cs
        |    |_ EntityFrameworkCore/
        |    |    |_ SocialMediaDbContext.cs
        |    |_ Migrations/
        |    |    |_ init.cs
        |    |_ Repositories/
        |    |    |_ Abstract/
        |    |    |    |_ IPostRepository.cs
        |    |    |    |_ ICommentRepository.cs
        |    |    |    |_ IFriendRequestRepository.cs
        |    |    |    |_ IFriendshipRepository.cs
        |    |    |    |_ IMessageRepository.cs
        |    |    |    |_ IReactionRepository.cs
        |    |    |    |_ INotificationRepository.cs
        |    |    |    |_ IProfileRepository.cs
        |    |    |    |_ ITagRepository.cs
        |    |    |_ Concrete/
        |    |         |_ Dapper/
        |    |         |    |_ empty.txt
        |    |         |_ EntityFrameworkCore/
        |    |              |_ EFPostRepository.cs
        |    |              |_ EFCommentRepository.cs
        |    |              |_ EFFriendRequestRepository.cs
        |    |              |_ EFFriendshipRepository.cs
        |    |              |_ EFMessageRepository.cs
        |    |              |_ EFReactionRepository.cs
        |    |              |_ EFNotificationRepository.cs
        |    |              |_ EFProfileRepository.cs
        |    |              |_ EFTagRepository.cs
        |    |_ ConfigurationServices.cs
        |_ Entities/
        |    |_ Auth/
        |    |    |_ AppUser.cs
        |    |    |_ TokenOptions.cs
        |    |    |_ RefreshToken.cs
        |    |_ DTOs/
        |    |    |_ Auth/
        |    |    |    |_ LoginDto.cs
        |    |    |    |_ RegisterDto.cs
        |    |    |_ Post/
        |    |    |    |_ PostCreateDto.cs
        |    |    |    |_ PostResponseDto.cs
        |    |    |    |_ PostUpdateDto.cs
        |    |    |_ Comment/
        |    |    |    |_ CommentCreateDto.cs
        |    |    |    |_ CommentResponseDto.cs
        |    |    |    |_ CommentUpdateDto.cs
        |    |    |_ FriendRequest/
        |    |    |    |_ FriendRequestCreateDto.cs
        |    |    |    |_ FriendRequestResponseDto.cs
        |    |    |    |_ FriendRequestUpdateDto.cs
        |    |    |_ Friendship/
        |    |    |    |_ FriendshipCreateDto.cs
        |    |    |    |_ FriendshipResponseDto.cs
        |    |    |    |_ FriendshipUpdateDto.cs
        |    |    |_ Message/
        |    |    |    |_ MessageCreateDto.cs
        |    |    |    |_ MessageResponseDto.cs
        |    |    |    |_ MessageUpdateDto.cs
        |    |    |_ Reaction/
        |    |    |    |_ ReactionCreateDto.cs
        |    |    |    |_ ReactionResponseDto.cs
        |    |    |    |_ ReactionUpdateDto.cs
        |    |    |_ Notification/
        |    |    |    |_ NotificationCreateDto.cs
        |    |    |    |_ NotificationResponseDto.cs
        |    |    |    |_ NotificationUpdateDto.cs
        |    |    |_ Profile/
        |    |    |    |_ ProfileCreateDto.cs
        |    |    |    |_ ProfileResponseDto.cs
        |    |    |    |_ ProfileUpdateDto.cs
        |    |    |_ Tag/
        |    |         |_ TagCreateDto.cs
        |    |         |_ TagResponseDto.cs
        |    |         |_ TagUpdateDto.cs
        |    |_ Common/
        |    |    |_ BaseEntity.cs
        |    |_ Concrete/
        |         |_ Post.cs
        |         |_ Comment.cs
        |         |_ FriendRequest.cs
        |         |_ Friendship.cs
        |         |_ Message.cs
        |         |_ Reaction.cs
        |         |_ Notification.cs
        |         |_ Profile.cs
        |         |_ Tag.cs
        |_ WebAPI/
        |    |_ Controllers/
        |    |    |_ Auth/
        |    |    |    |_ AuthController.cs
        |    |    |_ PostsController.cs
        |    |    |_ CommentsController.cs
        |    |    |_ FriendRequestsController.cs
        |    |    |_ FriendshipsController.cs
        |    |    |_ MessagesController.cs
        |    |    |_ ReactionsController.cs
        |    |    |_ NotificationsController.cs
        |    |    |_ ProfilesController.cs
        |    |    |_ TagsController.cs
        |    |_ Properties/
        |    |    |_ launchSettings.json
        |    |_ applicationsettings.json
        |    |_ Program.cs
        |_ READ_ME.md
        |_ SMABackendSolution.sln


##### **SETUP COMMANDS** #####
    CREATE SOLUTION:
        dotnet new sln -n SMABackendSolution --format sln;
    CREATE PROJECTS:
        dotnet new classlib -n Business;
        dotnet new classlib -n Core;
        dotnet new classlib -n DataAccessLayer;
        dotnet new classlib -n Entities;
        dotnet new webapi -n WebAPI --framework net10.0;
    ADD PROJECTS TO THE SOLUTION:
        dotnet sln add ./Business/Business.csproj;
        dotnet sln add ./Core/Core.csproj;
        dotnet sln add ./DataAccessLayer/DataAccessLayer.csproj;
        dotnet sln add ./Entities/Entities.csproj;
        dotnet sln add ./WebAPI/WebAPI.csproj;
    CREATE FOLDERS:
        mkdir ./Business/Profiles;
        mkdir ./Business/Services;
        mkdir ./Business/Services/Abstract;
        mkdir ./Business/Services/Concrete;
        mkdir ./Business/Utilities;
        mkdir ./Business/Utilities/Constants;
        mkdir ./Business/Validators;
        mkdir ./Business/Validators/Post;
        mkdir ./Business/Validators/Comment;
        mkdir ./Business/Validators/FriendRequest;
        mkdir ./Business/Validators/Friendship;
        mkdir ./Business/Validators/Message;
        mkdir ./Business/Validators/Reaction;
        mkdir ./Business/Validators/Notification;
        mkdir ./Business/Validators/Profile;
        mkdir ./Business/Validators/Tag;
        mkdir ./Core/DataAccessLayer;
        mkdir ./Core/DataAccessLayer/Repositories;
        mkdir ./Core/DataAccessLayer/Repositories/Abstract;
        mkdir ./Core/DataAccessLayer/Repositories/Concrete;
        mkdir ./Core/DataAccessLayer/Repositories/Concrete/EntityFrameworkCore;
        mkdir ./Core/Entities;
        mkdir ./Core/Entities/Abstract;
        mkdir ./Core/Utilities;
        mkdir ./Core/Utilities/Exceptions;
        mkdir ./Core/Utilities/Result;
        mkdir ./Core/Utilities/Result/Abstract;
        mkdir ./Core/Utilities/Result/Concrete;
        mkdir ./DataAccessLayer/Configurations;
        mkdir ./DataAccessLayer/EntityFrameworkCore;
        mkdir ./DataAccessLayer/Migrations;
        mkdir ./DataAccessLayer/Repositories;
        mkdir ./DataAccessLayer/Repositories/Abstract;
        mkdir ./DataAccessLayer/Repositories/Concrete;
        mkdir ./DataAccessLayer/Repositories/Concrete/EntityFrameworkCore;
        mkdir ./Entities/Auth;
        mkdir ./Entities/DTOs;
        mkdir ./Entities/DTOs/Auth;
        mkdir ./Entities/DTOs/Post;
        mkdir ./Entities/DTOs/Comment;
        mkdir ./Entities/DTOs/FriendRequest;
        mkdir ./Entities/DTOs/Friendship;
        mkdir ./Entities/DTOs/Message;
        mkdir ./Entities/DTOs/Reaction;
        mkdir ./Entities/DTOs/Notification;
        mkdir ./Entities/DTOs/Profile;
        mkdir ./Entities/DTOs/Tag;
        mkdir ./Entities/Common;
        mkdir ./Entities/Concrete;
        mkdir ./WebAPI/Controllers;
        mkdir ./WebAPI/Controllers/Auth;
    INSTALL PACKAGES:
        cd Business;
        dotnet add package FluentValidation;
        dotnet add package FluentValidation.AspNetCore;
        dotnet add package AutoMapper.Extensions.Microsoft.DependencyInjection --version 12.0.1;
        cd ..;
        cd Core;
        cd ..;
        cd DataAccessLayer;
        dotnet add package Microsoft.EntityFrameworkCore --version 10.0.3;
        dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 10.0.3;
        dotnet add package Microsoft.EntityFrameworkCore.Tools --version 10.0.3;
        dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore --version 10.0.3;
        dotnet new tool-manifest;
        dotnet tool install dotnet-ef --version 10.0.3;
        cd ..;
        cd Entities;
        dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore --version 10.0.3;
        cd ..;
        cd WebAPI;
        dotnet add package AutoMapper --version 12.0.1;
        dotnet add package Microsoft.EntityFrameworkCore.Design --version 10.0.3;
        dotnet add package Swashbuckle.AspNetCore;
        dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer --version 10.0.3;
        cd ..;
    ADD REFERENCES:
        cd Business;
        dotnet add reference ../Core/Core.csproj;
        dotnet add reference ../DataAccessLayer/DataAccessLayer.csproj;
        dotnet add reference ../Entities/Entities.csproj;
        cd ..;
        cd Core;
        cd ..;
        cd DataAccessLayer;
        dotnet add reference ../Core/Core.csproj;
        dotnet add reference ../Entities/Entities.csproj;
        cd ..;
        cd Entities;
        dotnet add reference ../Core/Core.csproj;
        cd ..;
        cd WebAPI;
        dotnet add reference ../Business/Business.csproj;
        dotnet add reference ../DataAccessLayer/DataAccessLayer.csproj;
        dotnet add reference ../Entities/Entities.csproj;
        cd ..;
    CREATE FILES:
        dotnet new class -n Class1;
        dotnet new apicontroller -n ValuesController;
        dotnet new interface -n IName;
    BUILD:
        dotnet build;


##### **APP USAGE** #####
    LAUNCH SERVER:
        cd WebAPI;
        dotnet run;
        cd ..;
    MIGRATE:
        cd DAL;
        dotnet ef migrations add Init -s ../WebAPI/WebAPI.csproj;
        dotnet ef database update -s ../WebAPI/WebAPI.csproj;
        cd ..;
