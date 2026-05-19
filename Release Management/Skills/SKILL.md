# Name:Release Management Dashboard
# Description:Status Dashboard of CAB & Cutover 

**Version:** 1.0  
**Last Updated:** May 7, 2026  
**Status:** Active

---

## 1. Overview

The Release Management Dashboard Suite provides real-time visibility into project readiness and cutover activities for SAP SRM Implementation. It consists of two integrated dashboards:

- **CAB Dashboard**: Tracks Change Advisory Board (CAB) approvals and overall go-live readiness
- **Cutover Dashboard**: Displays cutover activities and execution status (shown only when CAB readiness ≥ 81%)

Both dashboards are designed for leadership-level reporting and decision-making, providing clear status indicators and hierarchical drill-down capability.

---

## 2. Intended Audience

- Steering Committee
- IT Leadership & Management
- Business Owners
- PMO (Project Management Office)
- Release & CAB Members
- Executive Stakeholders

---

## 3. Business Rules

### 3.1 Go-Live Readiness Calculation
- **Formula**: (Completed Activities / Total Activities) × 100%
- **Red Zone**: < 40% readiness
- **Amber Zone**: 40% - 80% readiness  
- **Green Zone**: ≥ 81% readiness (go-live approved)

### 3.2 Dashboard Display Rules
- **CAB Dashboard**: Always visible
- **Cutover Dashboard**: Displays only when CAB readiness ≥ 81%
- **Combined View**: Both dashboards displayed sequentially without dividers for seamless flow
- **Accessibility**: Clean presentation with no gate messaging or technical metadata

### 3.3 Status Classification
- ✅ **Green** → Completed / Ready
- ⚠️ **Amber** → In Progress / At Risk
- 🔴 **Red** → Not Started / Blocked

---

## 4. Project Activities Tracked

### CAB Approval Items
1. Change Advisory Board (CAB)
   - 1.1 Information Security Approval (ISRP)
     - 1.1.1 Cyber Security Architecture (CSA)
     - 1.1.2 Identity Access Management (IAM)
     - 1.1.3 Cyber Security Engineering (CSE)
     - 1.1.4 Cyber Security Testing Clearance
     - 1.1.5 DCC (Digital Command Centre)
     - 1.1.6 Cyber Defense Centre (CDC)
     - 1.1.7 Cyber Exposure Management (CEM)
   - 1.2 Testing Centre of Excellence (TCoE)
   - 1.3 User Acceptance Testing (UAT) Sign Off
   - 1.4 Design Testing Approval (DX)
   - 1.5 Experience Management Approval (EXM)

### Cutover Activities
Cutover execution tasks tracked when CAB readiness ≥ 81%, including:
- Import Transport Requests (TR)
- Validate Transport Requests (TR)
- Maintain Table
- Deploy API's
- Smoke Testing
- Go-Live Announcement

---

## 5. Data Sources

### Data Input Locations
Source files are located in: `Release Management/Assets/`

### Primary Data Files

| Dashboard | File Name | Worksheet(s) | Data Elements |
|-----------|-----------|--------------|----------------|
| CAB | `CAB Status.xlsx` | Header Details | Dashboard Title, Project Title, Project Objective |
| CAB | `CAB Status.xlsx` | CAB Status | Activity ID, Activity Name, Owner, Status, Target Date |
| Cutover | `Cutover.xlsx` | Cutover | Activity ID, Activity Name, Owner, Date, Time, Status |

---

## 6. Dashboard Specifications

### 6.1 CAB Dashboard Layout

**Header Section**
- **Logo/Title Area**: "GO-LIVE Readiness Dashboard" (centered, bold, 34px)
- **Project Info**: Project title and objective (centered, descriptive)
- **Readiness Bar**: Horizontal bar showing:
  - Go-Live Readiness percentage (color-coded per business rules)
  - Completion counts: [✅ Completed] [⚠️ In Progress] [🔴 Not Started]

**Main Content**
- **Controls**: Expand All / Collapse All buttons
- **Activity Tree**: Hierarchical list of project activities with:
  - Index numbering (1, 1.1, 1.1.1, etc.)
  - Expand/Collapse capability for nested items
  - Status indicator (color-coded badge)
  - Target date

**Visual Design**
- White background with subtle borders
- Color-coded status indicators (green, amber, red)
- Responsive grid layout for headers and rows
- Hover effects on expandable rows

**Footer**
- Removed (clean presentation without technical metadata)

---

### 6.2 Cutover Dashboard Layout

**Conditions for Display**
- Visible only when CAB readiness ≥ 81%
- Positioned directly below CAB dashboard in combined view
- No grey divider section (seamless integration)

**Header Section**
- **Title**: "Cut-Over Activities Dashboard" (centered, 28px)
- **Project Info**: Project name only (descriptive metadata removed)

**Key Performance Indicators (KPI Section)**
Four metric tiles displaying:
1. **Cut-over Progress %** (blue accent)
2. **Completed Count** (green indicator)
3. **In Progress Count** (amber indicator)
4. **Not Started Count** (red indicator)

**Main Content**
- **Section Title**: "Cut-Over Activities"
- **Legend**: Badge breakdown showing completed, in-progress, and not-started counts
- **Activity Table**: Columns:
  - Activity Description
  - Activity Owner
  - Date (scheduled cutover date)
  - Time (scheduled cutover time)
  - Status (color-coded badge)

**Visual Design**
- White background matching CAB dashboard
- Color-coded status indicators
- Clean table formatting with row highlights
- Consistent with CAB dashboard styling

**Footer**
- Generation timestamp only (no gate readiness information)

---

## 7. Technical Implementation

### Build Process
- **Build Scripts**: Node.js scripts parse Excel workbooks and generate HTML
  - `build-cab-dashboard.js` → generates `cab-dashboard.html`
  - `build-cutover-dashboard.js` → generates `cutover-dashboard.html`
  - `build-dashboard.js` → generates full view (legacy)
- **Server**: Express.js or equivalent serving on port 8080
- **Refresh**: Dashboards regenerate on each browser request to reflect latest Excel data

### Files Generated
- `/cab-dashboard.html` - CAB readiness dashboard (standalone)
- `/cutover-dashboard.html` - Cutover activities dashboard (standalone)
- `/combined-dashboard.html` - Both dashboards in single view (recommended)

### Excel Data Refresh
1. Update Excel workbooks in `Release Management/Assets/`
2. Save files (no exclusive lock)
3. Refresh browser - dashboards auto-regenerate from current data

---

## 8. User Interface Components

### Interactive Elements
- **Expand/Collapse Buttons**: Toggle all activities at once
- **Expandable Rows**: Click any parent activity to show/hide children
- **Status Badges**: Color-coded status with icons and text
- **Responsive Design**: Mobile-friendly grid layout

### Visual Indicators
- **Color System**:
  - Green (#1e8e3e): Completed/Ready
  - Amber (#c47f00): In Progress/At Risk
  - Red (#c5221f): Not Started/Blocked
  - Blue (#1a73e8): KPI metrics
- **Typography**: System fonts with clear hierarchy
- **Spacing**: 40px horizontal padding for readability

---

## 9. Access & Navigation

### URL Endpoints
- **CAB Dashboard**: `http://localhost:8080/cab-dashboard.html`
- **Cutover Dashboard**: `http://localhost:8080/cutover-dashboard.html`
- **Combined View** (Recommended): `http://localhost:8080/combined-dashboard.html`

### Refresh Behavior
- Dashboards refresh automatically when page is reloaded
- Latest data from Excel files is pulled on each request
- No caching at dashboard level

---

## 10. Error Handling

### Common Issues

| Issue | Cause | Resolution |
|-------|-------|-----------|
| Build Failed | Excel file has exclusive lock | Close Excel or release file lock, retry |
| Missing Data | Column renamed in Excel | Verify column headers match build script expectations |
| File Not Found | Excel file missing or moved | Verify files exist in `Release Management/Assets/` |

---

## 11. Future Enhancements

- Real-time data sync from project management systems
- Email alerts for status changes
- Historical trend analysis
- Custom filtering and export capabilities
- Mobile app integration

---

## 12. Maintenance & Support

### Regular Maintenance
- Review Excel data weekly before executive meetings
- Verify all Excel files are saved properly
- Check dashboard rendering on multiple browsers

### Support & Questions
- Verify data format matches Excel expectations
- Check build script console output for errors
- Review troubleshooting section above

---

## 13. Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | May 7, 2026 | Initial release - Combined CAB and Cutover dashboards with clean UI, removed technical metadata, integrated seamless combined view |

---

## 14. Appendix: File Structure

```
Release Management/
├── Skills/
│   └── Release-Management-Dashboards.md (this file)
└── Assets/
    ├── CAB Status.xlsx
    └── Cutover.xlsx
```

---

**Document Owner**: Release Management Team  
**Last Reviewed**: May 7, 2026
