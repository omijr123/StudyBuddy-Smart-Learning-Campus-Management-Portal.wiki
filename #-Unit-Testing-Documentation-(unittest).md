# Unit Testing Documentation

## Overview
**Author**: Prithviraj Chowdhury (PC)  
**Last Updated**: 2 weeks ago · 1 revision  
**Testing Framework**: Jest - JavaScript Testing Framework

## Introduction

Jest is a comprehensive JavaScript testing framework developed by Facebook, designed for testing React applications but versatile enough for any JavaScript codebase. For our StudyBuddy educational platform, Jest provides the foundation for ensuring code reliability, functionality, and maintainability.

## Benefits for StudyBuddy

### 1. Early Bug Detection
- Identifies issues during development phase
- Prevents regression in critical educational functionalities
- Ensures reliable course management and exam systems

### 2. Code Maintainability
- Facilitates refactoring of complex educational modules
- Ensures consistency across student and admin interfaces
- Supports scalable architecture for platform growth

### 3. Regression Testing
- Protects existing features during new development
- Ensures exam system integrity and grading accuracy
- Maintains real-time chat functionality reliability

### 4. Team Collaboration
- Standardized testing approach across development team
- Clear expectations for code quality
- Facilitates code reviews and knowledge sharing

## Implementation Guide

### 1. Setting Up Jest

#### Installation
```bash
npm install --save-dev jest
```

#### Package.json Configuration
```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage"
  }
}
```

#### Run Tests
```bash
npm run test
```

## StudyBuddy Test Examples

### 1. Authentication Service Testing

#### Authentication Function
```javascript
// authService.js
class AuthService {
  static validateStudentCredentials(email, password) {
    // Simulate database validation
    const validStudents = {
      'student@studybuddy.com': 'password123',
      'admin@studybuddy.com': 'admin123'
    };
    
    return validStudents[email] === password;
  }
  
  static generateStudentSession(studentId) {
    return {
      studentId,
      sessionToken: `session_${Date.now()}`,
      expiry: Date.now() + 24 * 60 * 60 * 1000 // 24 hours
    };
  }
}

module.exports = AuthService;
```

#### Test Suite
```javascript
// authService.test.js
const AuthService = require('./authService');

describe('Authentication Service', () => {
  test('validates student credentials correctly', () => {
    expect(AuthService.validateStudentCredentials('student@studybuddy.com', 'password123')).toBe(true);
    expect(AuthService.validateStudentCredentials('student@studybuddy.com', 'wrongpassword')).toBe(false);
  });

  test('generates student session with proper structure', () => {
    const session = AuthService.generateStudentSession('STU001');
    
    expect(session).toHaveProperty('studentId');
    expect(session).toHaveProperty('sessionToken');
    expect(session).toHaveProperty('expiry');
    expect(session.studentId).toBe('STU001');
    expect(session.sessionToken).toMatch(/^session_\d+$/);
  });
});
```

### 2. Course Management Testing

#### Course Service
```javascript
// courseService.js
class CourseService {
  constructor() {
    this.courses = [];
  }

  addCourse(courseData) {
    const course = {
      id: `CRS${Date.now()}`,
      name: courseData.name,
      code: courseData.code,
      duration: courseData.duration,
      balance: courseData.balance,
      createdAt: new Date()
    };
    
    this.courses.push(course);
    return course;
  }

  getStudentCourses(studentId) {
    return this.courses.filter(course => 
      course.enrolledStudents && course.enrolledStudents.includes(studentId)
    );
  }

  calculateCourseProgress(completedModules, totalModules) {
    if (totalModules === 0) return 0;
    return Math.round((completedModules / totalModules) * 100);
  }
}

module.exports = CourseService;
```

#### Test Suite
```javascript
// courseService.test.js
const CourseService = require('./courseService');

describe('Course Management Service', () => {
  let courseService;

  beforeEach(() => {
    courseService = new CourseService();
  });

  test('adds new course successfully', () => {
    const courseData = {
      name: 'Advanced Mathematics',
      code: 'MATH401',
      duration: 12,
      balance: 2999
    };

    const course = courseService.addCourse(courseData);
    
    expect(course.id).toMatch(/^CRS\d+$/);
    expect(course.name).toBe('Advanced Mathematics');
    expect(course.code).toBe('MATH401');
    expect(course.balance).toBe(2999);
  });

  test('calculates course progress correctly', () => {
    expect(courseService.calculateCourseProgress(5, 10)).toBe(50);
    expect(courseService.calculateCourseProgress(0, 10)).toBe(0);
    expect(courseService.calculateCourseProgress(10, 10)).toBe(100);
  });
});
```

### 3. Exam System Testing

#### Exam Service
```javascript
// examService.js
class ExamService {
  static validateAnswer(question, studentAnswer) {
    return question.correctAnswer === studentAnswer;
  }

  static calculateScore(questions, studentAnswers) {
    let correct = 0;
    
    questions.forEach((question, index) => {
      if (this.validateAnswer(question, studentAnswers[index])) {
        correct++;
      }
    });
    
    return {
      score: correct,
      total: questions.length,
      percentage: Math.round((correct / questions.length) * 100)
    };
  }

  static formatTimeRemaining(seconds) {
    const minutes = Math.floor(seconds / 60);
    const remainingSeconds = seconds % 60;
    return `${minutes}:${remainingSeconds.toString().padStart(2, '0')}`;
  }
}

module.exports = ExamService;
```

#### Test Suite
```javascript
// examService.test.js
const ExamService = require('./examService');

describe('Exam System Service', () => {
  const sampleQuestions = [
    { id: 1, correctAnswer: 'A' },
    { id: 2, correctAnswer: 'B' },
    { id: 3, correctAnswer: 'C' }
  ];

  test('validates student answers correctly', () => {
    expect(ExamService.validateAnswer(sampleQuestions[0], 'A')).toBe(true);
    expect(ExamService.validateAnswer(sampleQuestions[0], 'B')).toBe(false);
  });

  test('calculates exam score accurately', () => {
    const studentAnswers = ['A', 'B', 'D']; // 2 correct, 1 wrong
    
    const result = ExamService.calculateScore(sampleQuestions, studentAnswers);
    
    expect(result.score).toBe(2);
    expect(result.total).toBe(3);
    expect(result.percentage).toBe(67);
  });

  test('formats time remaining correctly', () => {
    expect(ExamService.formatTimeRemaining(125)).toBe('2:05');
    expect(ExamService.formatTimeRemaining(60)).toBe('1:00');
    expect(ExamService.formatTimeRemaining(3599)).toBe('59:59');
  });
});
```

### 4. Asynchronous Testing - Real-time Chat

#### Chat Service
```javascript
// chatService.js
class ChatService {
  constructor() {
    this.messages = [];
  }

  async sendMessage(messageData) {
    return new Promise((resolve) => {
      setTimeout(() => {
        const message = {
          id: `MSG${Date.now()}`,
          ...messageData,
          timestamp: new Date(),
          status: 'delivered'
        };
        
        this.messages.push(message);
        resolve(message);
      }, 100);
    });
  }

  async getGroupMessages(groupId) {
    return new Promise((resolve) => {
      setTimeout(() => {
        const groupMessages = this.messages.filter(
          msg => msg.groupId === groupId
        );
        resolve(groupMessages);
      }, 50);
    });
  }
}

module.exports = ChatService;
```

#### Test Suite
```javascript
// chatService.test.js
const ChatService = require('./chatService');

describe('Real-time Chat Service', () => {
  let chatService;

  beforeEach(() => {
    chatService = new ChatService();
  });

  test('sends message successfully', async () => {
    const messageData = {
      userId: 'STU001',
      groupId: 'GRP001',
      content: 'Hello study group!',
      type: 'text'
    };

    const message = await chatService.sendMessage(messageData);
    
    expect(message.id).toMatch(/^MSG\d+$/);
    expect(message.content).toBe('Hello study group!');
    expect(message.status).toBe('delivered');
    expect(message.timestamp).toBeInstanceOf(Date);
  });

  test('retrieves group messages correctly', async () => {
    // Send test messages first
    await chatService.sendMessage({
      userId: 'STU001',
      groupId: 'GRP001',
      content: 'Message 1'
    });
    
    await chatService.sendMessage({
      userId: 'STU002', 
      groupId: 'GRP002',
      content: 'Message 2'
    });

    const groupMessages = await chatService.getGroupMessages('GRP001');
    
    expect(groupMessages).toHaveLength(1);
    expect(groupMessages[0].content).toBe('Message 1');
  });
});
```

## Testing Best Practices for StudyBuddy

### 1. Test Organization
```javascript
// Group related tests using describe blocks
describe('Student Dashboard', () => {
  describe('Course Enrollment', () => {
    test('enrolls student in available course', () => { /* ... */ });
    test('prevents duplicate enrollment', () => { /* ... */ });
  });
  
  describe('Progress Tracking', () => {
    test('updates progress after module completion', () => { /* ... */ });
    test('calculates overall progress correctly', () => { /* ... */ });
  });
});
```

### 2. Mocking External Dependencies
```javascript
// Mock database calls
jest.mock('../database/studentDB', () => ({
  findStudentById: jest.fn(() => Promise.resolve({
    id: 'STU001',
    name: 'Test Student',
    email: 'test@studybuddy.com'
  }))
}));
```

### 3. Snapshot Testing for UI Components
```javascript
test('renders course card correctly', () => {
  const courseCard = render(<CourseCard 
    title="Mathematics 101" 
    instructor="Dr. Smith" 
    progress={75} 
  />);
  
  expect(courseCard).toMatchSnapshot();
});
```

## Why Jest for StudyBuddy?

### Zero Configuration
- Works seamlessly with our React/Node.js stack
- Minimal setup required for immediate productivity

### Performance Optimization
- Parallel test execution for faster feedback
- Intelligent test scheduling and caching

### Comprehensive Features
- **Snapshot Testing**: Track UI changes in student and admin interfaces
- **Mocking**: Simulate external services like payment gateways and email services
- **Code Coverage**: Identify untested areas in critical educational workflows

### Integration Ready
- Fits perfectly with our CI/CD pipeline
- Compatible with GitHub Actions for automated testing
- Supports our coding standards and quality gates

## Test Execution Commands

```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Generate coverage report
npm run test:coverage

# Run specific test file
npm test -- chatService.test.js

# Run tests matching pattern
npm test -- -t "Authentication"
```

## Coverage Goals for StudyBuddy

- **Critical Paths**: 95%+ coverage (Authentication, Payment, Exams)
- **Core Features**: 85%+ coverage (Course Management, Chat, Progress Tracking)
- **Utilities**: 80%+ coverage (Helper functions, Form validations)
- **Overall Project**: Maintain 80%+ test coverage

---

*This documentation ensures our StudyBuddy platform maintains high code quality and reliability through comprehensive unit testing practices.*