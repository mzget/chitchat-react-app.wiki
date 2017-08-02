```javascript
export class ChitChatAccount {
    _id: string;
    username: string;
    password: string;
    firstname: string;
    lastname: string;
    social_type: string;
    social_id: string;
    social_token: string;
    tel: string;
    email: string;
    avatar: string;
    status: string;
    lastModified: Date;
    memberOfRooms: string[];
    favoriteUsers: string[]; // user_id
    favoriteGroups: string[]; // room_id
    closedNoticeUsers: string[]; // user_id
    closedNoticeGroups: string[]; // room_id
    deviceTokens: string[];
    teams: string[];
}
```