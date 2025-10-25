## 📋 **Revised Plan: Flat Structure**

### **Final Folder Structure:**
```
backend/
├── prisma/
│   └── schema.prisma
│
└── src/
    ├── controllers/
    │   ├── session.controller.js          # Session CRUD & management
    │   ├── schedule.controller.js         # Schedule viewing & management
    │   ├── attendance.controller.js       # Attendance marking & reports
    │   ├── academic-period.controller.js  # Academic period management
    │   ├── class.controller.js            # Class management
    │   ├── user.controller.js             # User profile & auth
    │   └── admin.controller.js            # Admin-specific operations
    │
    ├── services/
    │   ├── session.service.js
    │   ├── schedule.service.js
    │   ├── attendance.service.js
    │   ├── academic-period.service.js
    │   ├── class.service.js
    │   ├── user.service.js
    │   └── admin.service.js
    │
    ├── validations/
    │   ├── session.validation.js
    │   ├── schedule.validation.js
    │   ├── attendance.validation.js
    │   ├── class.validation.js
    │   └── auth.validation.js
    │
    ├── helpers/
    │   ├── date.helper.js              # Date utilities (getStartOfWeek, etc.)
    │   ├── aggregation.helper.js       # Data aggregation (groupBy, countBy)
    │   ├── format.helper.js            # Response formatting
    │   └── query.helper.js             # Query building utilities
    │
    ├── routes/
    │   ├── index.js                    # Main router aggregator
    │   ├── student.routes.js           # Student-specific routes
    │   ├── teacher.routes.js           # Teacher-specific routes
    │   ├── admin.routes.js             # Admin-specific routes
    │   └── common.routes.js            # Shared routes (profile, etc.)
    │
    ├── middleware/
    │   ├── auth.middleware.js
    │   ├── role.middleware.js
    │   └── error.middleware.js
    │
    ├── utils/
    │   └── response.util.js            # Standard response formats
    │
    ├── error/
    │   └── response-error.js
    │
    ├── application/
    │   └── database.js                 # Prisma client
    │
    └── index.js                        # App entry point
```

---

## 🗂️ **What Goes Where?**

### **1. session.service.js** - Session Business Logic
```
Functions:
├── createSession()              # Teacher creates session
├── getSession()                 # Get session details
├── getSessionsList()            # List sessions for a schedule
├── updateSessionStatus()        # Update status (ongoing → completed)
├── endSession()                 # Close session
├── getActiveSessions()          # Get ongoing sessions
└── getSessionStatistics()       # Admin: session stats
```

### **2. schedule.service.js** - Schedule Business Logic
```
Functions:
├── getScheduleByDate()          # Daily schedule view
├── getWeeklySchedule()          # Weekly timetable
├── getScheduleByAcademicPeriod() # ALL schedules in a period
├── getTeacherSchedules()        # Teacher's classes
├── getClassSchedules()          # Class's subjects
├── createSchedule()             # Admin: Create schedule
├── updateSchedule()             # Admin: Update schedule
└── deleteSchedule()             # Admin: Delete schedule
```

### **3. attendance.service.js** - Attendance Business Logic
```
Functions:
├── markAttendance()             # Mark single student
├── bulkMarkAttendance()         # Mark multiple students
├── updateAttendance()           # Update attendance record
├── getStudentAttendanceSummary() # Student's summary
├── getClassAttendanceReport()   # Class report
├── getAttendanceHistory()       # Historical data
├── exportAttendance()           # Export to CSV/PDF
└── getAttendanceStatistics()    # Admin: overall stats
```

### **4. academic-period.service.js** - Period Management
```
Functions:
├── getAcademicPeriods()         # List all periods
├── getActivePeriod()            # Get current period
├── createPeriod()               # Admin: Create period
├── updatePeriod()               # Admin: Update period
└── activatePeriod()             # Admin: Set as active
```

### **5. class.service.js** - Class Management
```
Functions:
├── getClasses()                 # List all classes
├── getClass()                   # Get class details
├── getClassStudents()           # Students in class
├── createClass()                # Admin: Create class
├── updateClass()                # Admin: Update class
├── assignStudents()             # Admin: Assign students
└── assignHomeroom()             # Admin: Assign homeroom teacher
```

---

## 🚀 **Migration Plan (Flat Structure)**

### **Phase 1: Create New Structure (Day 1-2)**
```
Step 1: Create folders
├── Create services/ folder
├── Create helpers/ folder
└── Rename existing files

Step 2: Keep old files temporarily
├── Rename class-session-controller.js → class-session-controller.OLD.js
└── Rename class-session-service.js → class-session-service.OLD.js
```

### **Phase 2: Extract Session Logic (Day 3-4)**
```
Create new files:
├── services/session.service.js
├── controllers/session.controller.js
└── validations/session.validation.js

Move functions:
├── createSession() → session.service.js
├── getSession() → session.service.js
├── getSessionsList() → session.service.js
└── updateSession() → session.service.js
```

### **Phase 3: Extract Schedule Logic (Day 5-6)**
```
Create new files:
├── services/schedule.service.js
├── controllers/schedule.controller.js
└── validations/schedule.validation.js

Move functions:
├── getScheduleByDate() → schedule.service.js
├── getWeeklySchedule() → schedule.service.js
├── getScheduleByAcademicPeriod() → schedule.service.js
└── getTeacherSchedules() → schedule.service.js
```

### **Phase 4: Extract Attendance Logic (Day 7-8)**
```
Create new files:
├── services/attendance.service.js
├── controllers/attendance.controller.js
└── validations/attendance.validation.js

Move functions:
├── markAttendance() → attendance.service.js
├── getAttendanceSummary() → attendance.service.js
└── updateAttendance() → attendance.service.js
```

### **Phase 5: Extract Helpers (Day 9-10)**
```
Create:
├── helpers/date.helper.js
│   ├── getStartOfWeek()
│   ├── getEndOfWeek()
│   └── convertToPrismaDay()
│
├── helpers/aggregation.helper.js
│   ├── groupByKey()
│   ├── calculateSummary()
│   └── countByStatus()
│
└── helpers/format.helper.js
    ├── formatScheduleResponse()
    └── formatSessionResponse()
```

### **Phase 6: Reorganize Routes (Day 11-12)**
```
Create route files:
├── routes/student.routes.js
├── routes/teacher.routes.js
└── routes/admin.routes.js

Update routes/index.js to aggregate all routes
```

### **Phase 7: Add Admin Features (Day 13-20)**
```
Create admin files:
├── services/admin.service.js
├── controllers/admin.controller.js
└── routes/admin.routes.js

Implement admin features:
├── Class management
├── Schedule management
├── Academic period management
└── Reports & statistics
