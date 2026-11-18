# DN-24970: Add foremen notification for late arrivals (#15641)

[https://github.com/beti-safety/beti/pull/15641](https://github.com/beti-safety/beti/pull/15641)

41 files · +4239 −52 · 8 generated files are collapsed

<details>
<summary>Files changed</summary>

| File | Status | Added | Removed |
|---|---|---|---|
| `nest-server/apps/attendance/src/domain/attendance.service.spec.ts` | added | +20 | −0 |
| `nest-server/apps/attendance/src/domain/attendance.service.ts` | modified | +2 | −1 |
| `nest-server/apps/notifications/contracts/events.ts` | modified | +11 | −0 |
| `nest-server/apps/notifications/src/notifications.module.ts` | modified | +2 | −0 |
| `nest-server/apps/notifications/src/queue/consumers/ptpLateArrivalForeman.spec.ts` | added | +60 | −0 |
| `nest-server/apps/notifications/src/queue/consumers/ptpLateArrivalForeman.ts` | added | +37 | −0 |
| `nest-server/apps/notifications/src/queue/host/registry.ts` | modified | +2 | −0 |
| `nest-server/apps/reports/src/domain/attendance-excel/attendance-excel.queries.ts` | modified | +3 | −2 |
| `nest-server/apps/reports/src/domain/attendance-excel/utils.spec.ts` | added | +16 | −0 |
| `nest-server/apps/reports/src/domain/attendance-excel/utils.ts` | modified | +2 | −1 |
| `nest-server/apps/safety-tasks/contracts/queue.ts` | modified | +6 | −0 |
| `nest-server/apps/safety-tasks/src/safety-tasks/data-access/attendance.dao.ts` | added | +50 | −0 |
| `nest-server/apps/safety-tasks/src/safety-tasks/data-access/meeting.dao.ts` | modified | +5 | −1 |
| `nest-server/apps/safety-tasks/src/safety-tasks/domain/notifications/safety-task-notifications.service.spec.ts` | modified | +233 | −7 |
| `nest-server/apps/safety-tasks/src/safety-tasks/domain/notifications/safety-task-notifications.service.ts` | modified | +125 | −5 |
| `nest-server/apps/safety-tasks/src/safety-tasks/queue/consumers/ptp-late-arrival.consumer.ts` | added | +16 | −0 |
| `nest-server/apps/safety-tasks/src/safety-tasks/queue/host/registry.ts` | modified | +3 | −0 |
| `nest-server/apps/safety-tasks/src/safety-tasks/safety-tasks.module.ts` | modified | +4 | −0 |
| `nest-server/apps/safety-tasks/src/shared/data-access/site-context.dao.spec.ts` | modified | +26 | −12 |
| `nest-server/apps/safety-tasks/src/shared/data-access/site-context.dao.ts` | modified | +30 | −11 |
| `nest-server/apps/safety-tasks/src/shared/infrastructure/prisma/generated/client.ts` | modified | +10 | −0 |
| `nest-server/apps/safety-tasks/src/shared/infrastructure/prisma/generated/internal/class.ts` | modified | +23 | −3 |
| `nest-server/apps/safety-tasks/src/shared/infrastructure/prisma/generated/internal/prismaNamespace.ts` | modified | +187 | −4 |
| `nest-server/apps/safety-tasks/src/shared/infrastructure/prisma/generated/models.ts` | modified | +2 | −0 |
| `nest-server/apps/safety-tasks/src/shared/infrastructure/prisma/generated/models/AttendanceDaily.ts` | added | +1334 | −0 |
| `nest-server/apps/safety-tasks/src/shared/infrastructure/prisma/generated/models/AttendanceStatus.ts` | added | +1218 | −0 |
| `nest-server/apps/safety-tasks/src/shared/infrastructure/prisma/generated/models/Site.ts` | modified | +266 | −1 |
| `nest-server/apps/safety-tasks/src/shared/infrastructure/prisma/generated/models/SiteWorkActivityStatus.ts` | modified | +350 | −1 |
| `nest-server/apps/safety-tasks/src/shared/infrastructure/prisma/schema.prisma` | modified | +28 | −0 |
| `nest-server/common/src/translations/i18n/en/notifications.json` | modified | +4 | −0 |
| `nest-server/common/src/translations/i18n/he/notifications.json` | modified | +2 | −0 |
| `server-shared/src/attendance/singleTerminalStatus.ts` | modified | +1 | −0 |
| `server-shared/src/safety-tasks/ptpLateArrival.spec.ts` | added | +37 | −0 |
| `server-shared/src/safety-tasks/ptpLateArrival.ts` | added | +28 | −0 |
| `server/src/db-watchers/config.ts` | modified | +6 | −0 |
| `server/src/db-watchers/processors/ptpLateArrivalProcessor.spec.ts` | added | +48 | −0 |
| `server/src/db-watchers/processors/ptpLateArrivalProcessor.ts` | added | +19 | −0 |
| `server/src/graphql/resolvers/employee/updateEmployeeSiteAttendanceStatus.ts` | modified | +10 | −1 |
| `server/src/modules/safety-tasks/participantsAdded.ts` | modified | +4 | −1 |
| `server/src/utils/worklog-attendance-statuses.ts` | modified | +1 | −1 |
| `shared/src/general/push-notifications-data.types.ts` | modified | +8 | −0 |

</details>

<details open>
<summary><code>nest-server/apps/attendance/src/domain/attendance.service.spec.ts</code> · added · +20 −0</summary>

```diff
@@ -0,0 +1,20 @@
+import { AttendanceDao } from '@attendance/data-access/attendance.dao';
+import { TimeEntrySource } from '@shared/safety/attendance/attendanceTable.types';
+import { AttendanceService } from './attendance.service';
+
+describe('AttendanceService.determineTimeEntrySource', () => {
+  let service: AttendanceService;
+  let warn: jest.SpyInstance;
+
+  beforeEach(() => {
+    service = new AttendanceService({} as AttendanceDao, {} as never);
+    warn = jest.spyOn(service['logger'], 'warn');
+  });
+
+  it.each([null, 'manual', 'add-participant'])('reason %s → Manual, no warning', reason => {
+    const record = { reportedByDevice: null, reportedBySystemReason: reason, status: 'PRESENT' };
+
+    expect(service['determineTimeEntrySource'](record as never)).toBe(TimeEntrySource.Manual);
+    expect(warn).not.toHaveBeenCalled();
+  });
+});
```

</details>

<details open>
<summary><code>nest-server/apps/attendance/src/domain/attendance.service.ts</code> · modified · +2 −1</summary>

```diff
@@ -9,6 +9,7 @@ import { EnqueueReportJobService } from '@attendance/infrastructure/enqueue-repo
 import { ATTENDANCE_TABLE_EXPORT } from 'apps/reports/contracts/queue';
 import { BackgroundTaskReferenceResponse } from 'apps/reports/contracts/http/types.gen';
 import { getLocalization } from '@shared/localization/get-localization';
+import { ADD_PARTICIPANT_SYSTEM_REASON } from '@server-shared/attendance/singleTerminalStatus';
 import { LocalizationType } from '@shared/general/localization';
 
 const MAX_PAGE_SIZE = 200;
@@ -287,7 +288,7 @@ export class AttendanceService {
       return TimeEntrySource.Employee;
     }
 
-    if (record.reportedBySystemReason === 'manual' || !record.reportedBySystemReason) {
+    if (!record.reportedBySystemReason || ['manual', ADD_PARTICIPANT_SYSTEM_REASON].includes(record.reportedBySystemReason)) {
       return TimeEntrySource.Manual;
     }
 
```

</details>

<details open>
<summary><code>nest-server/apps/notifications/contracts/events.ts</code> · modified · +11 −0</summary>

```diff
@@ -67,6 +67,7 @@ export enum NotificationEvents {
   WEEKLY_INCOMPLETED_TOOLBOX_REPORT = 'WEEKLY_INCOMPLETED_TOOLBOX_REPORT',
   WEEKLY_INCOMPLETED_TOOLBOX_REPORT_FOREMAN = 'WEEKLY_INCOMPLETED_TOOLBOX_REPORT_FOREMAN',
   DAILY_INCOMPLETED_SAFETY_TASK_REPORT_FOREMAN = 'DAILY_INCOMPLETED_SAFETY_TASK_REPORT_FOREMAN',
+  PTP_LATE_ARRIVAL_FOREMAN = 'PTP_LATE_ARRIVAL_FOREMAN',
   SEND_INCOMPLETE_EMPLOYEE_TASK_NOTIFICATION_TO_WORKER = 'SEND_INCOMPLETE_EMPLOYEE_TASK_NOTIFICATION_TO_WORKER',
   SAFETY_TOUR_REPORT = 'SAFETY_TOUR_REPORT',
   QUALITY_CHECKLIST_REPORT = 'QUALITY_CHECKLIST_REPORT',
@@ -246,6 +247,16 @@ export type NotificationsQueueDefinition = {
       relatedDate: DateOnly;
     }
   >;
+  [NotificationEvents.PTP_LATE_ARRIVAL_FOREMAN]: NotificationParams<
+    'push',
+    {
+      siteId: string;
+      siteName: string;
+      subcontractorName: string;
+      employeeName: string;
+      safetyTaskDisplayName: string;
+    }
+  >;
   [NotificationEvents.WEEKLY_INCOMPLETED_TOOLBOX_REPORT_FOREMAN]: NotificationParams<
     'push',
     {
```

</details>

<details open>
<summary><code>nest-server/apps/notifications/src/notifications.module.ts</code> · modified · +2 −0</summary>

```diff
@@ -53,6 +53,7 @@ import { SendBulkNotification } from './queue/consumers/sendBulkNotification';
 import { SendAuthSms } from './queue/consumers/sendAuthSms';
 import { SendOrientationInviteToWorkerEventConsumer } from './queue/consumers/sendOrientationInvite';
 import { DailyIncompletedSafetyTaskReportForemanEventConsumer } from './queue/consumers/dailyIncompletedSafetyTaskReportForeman';
+import { PtpLateArrivalForemanEventConsumer } from './queue/consumers/ptpLateArrivalForeman';
 import { WeeklyForemanIncompletedToolboxReportEventConsumer } from './queue/consumers/weeklyForemanIncompletedToolboxReport';
 import { getAppMode } from '@server-shared/tasks-queue/configuration';
 import { SendIncompleteEmployeeTaskSmsNotificationConsumer } from './queue/consumers/sendIncompleteEmployeeTaskSmsNotificationConsumer';
@@ -120,6 +121,7 @@ import { TasksExcelReportEmailConsumer } from './queue/consumers/tasksExcelRepor
     SendBulkNotification,
     SendOrientationInviteToWorkerEventConsumer,
     DailyIncompletedSafetyTaskReportForemanEventConsumer,
+    PtpLateArrivalForemanEventConsumer,
     SendIncompleteEmployeeTaskSmsNotificationConsumer,
     SafetyTourReportEventConsumer,
     QualityChecklistReportEventConsumer,
```

</details>

<details open>
<summary><code>nest-server/apps/notifications/src/queue/consumers/ptpLateArrivalForeman.spec.ts</code> · added · +60 −0</summary>

```diff
@@ -0,0 +1,60 @@
+import { PushNotificationLandingScreen } from '@shared/general/push-notifications-data.types';
+
+jest.mock('@shared/localization/get-localization', () => ({
+  getLocalization: () => ({ context: { locale: 'he' } }),
+}));
+
+import { PtpLateArrivalForemanEventConsumer } from './ptpLateArrivalForeman';
+import * as en from '@app/common/translations/i18n/en/notifications.json';
+import * as he from '@app/common/translations/i18n/he/notifications.json';
+
+describe('PtpLateArrivalForemanEventConsumer', () => {
+  it('localizes title and body and sends a PTP list deep link', async () => {
+    const consumer = new (PtpLateArrivalForemanEventConsumer as never as new () => Record<string, unknown>)();
+    const sendPush = jest.fn().mockResolvedValue(undefined);
+    const t = jest.fn((key: string) => `t:${key}`);
+    consumer.sendPush = sendPush;
+    consumer.translationsService = { t };
+
+    await (consumer.consume as (params: unknown) => Promise<unknown>)({
+      receivers: { push: ['tok-1', 'tok-2'] },
+      data: {
+        siteId: 'site-1',
+        siteName: 'Tower B',
+        subcontractorName: 'Acme Sub',
+        employeeName: 'John Doe',
+        safetyTaskDisplayName: 'PTP',
+      },
+    });
+
+    const args = { siteName: 'Tower B', subcontractorName: 'Acme Sub', employeeName: 'John Doe', safetyTaskName: 'PTP' };
+    expect(t).toHaveBeenCalledWith('notifications.PUSH_TITLE_PTP_LATE_ARRIVAL_FOREMAN', { lang: 'he', args });
+    expect(t).toHaveBeenCalledWith('notifications.PUSH_MESSAGE_PTP_LATE_ARRIVAL_FOREMAN', { lang: 'he', args });
+    expect(sendPush).toHaveBeenCalledWith({
+      to: ['tok-1', 'tok-2'],
+      title: 't:notifications.PUSH_TITLE_PTP_LATE_ARRIVAL_FOREMAN',
+      message: 't:notifications.PUSH_MESSAGE_PTP_LATE_ARRIVAL_FOREMAN',
+      data: {
+        openScreen: PushNotificationLandingScreen.PTP,
+        siteId: 'site-1',
+        quickFilterValue: 'TODAY',
+        analyticsNotificationType: 'PtpLateArrival',
+      },
+    });
+  });
+
+  it.each([
+    ['en', en],
+    ['he', he],
+  ])('%s has title and body with every argument', (_, dictionary: Record<string, string>) => {
+    const texts = [dictionary.PUSH_TITLE_PTP_LATE_ARRIVAL_FOREMAN, dictionary.PUSH_MESSAGE_PTP_LATE_ARRIVAL_FOREMAN];
+    expect(texts.join(' ')).toContain('{safetyTaskName}');
+    ['{employeeName}', '{subcontractorName}', '{siteName}'].forEach(arg => expect(texts[1]).toContain(arg));
+  });
+
+  it('en body has an English line and a Spanish line', () => {
+    const [englishLine, spanishLine] = en.PUSH_MESSAGE_PTP_LATE_ARRIVAL_FOREMAN.split('\n');
+    expect(englishLine).toContain('arrived at {siteName}');
+    expect(spanishLine).toContain('llegó a {siteName}');
+  });
+});
```

</details>

<details open>
<summary><code>nest-server/apps/notifications/src/queue/consumers/ptpLateArrivalForeman.ts</code> · added · +37 −0</summary>

```diff
@@ -0,0 +1,37 @@
+import { Injectable, Scope } from '@nestjs/common';
+
+import { NotificationEventConsumer } from './BaseEvent';
+import { NotificationEvents, NotificationsQueueDefinition } from 'apps/notifications/contracts/events';
+import { PushNotificationLandingScreen } from '@shared/general/push-notifications-data.types';
+import { getLocalization } from '@shared/localization/get-localization';
+import { PTPQuickFilter } from '@shared/safety/safety-tasks/safetyTasksConfiguration';
+import { TaskInput } from '@server-shared/tasks-queue/queue-definitions';
+
+const ANALYTICS_NOTIFICATION_TYPE = 'PtpLateArrival';
+
+@Injectable({ scope: Scope.TRANSIENT })
+class PtpLateArrivalForemanEventConsumer extends NotificationEventConsumer<NotificationEvents.PTP_LATE_ARRIVAL_FOREMAN> {
+  public consume = async (params: TaskInput<NotificationsQueueDefinition['PTP_LATE_ARRIVAL_FOREMAN']>) => {
+    const {
+      receivers,
+      data: { siteId, siteName, subcontractorName, employeeName, safetyTaskDisplayName },
+    } = params;
+
+    const lang = getLocalization().context.locale;
+    const args = { siteName, subcontractorName, employeeName, safetyTaskName: safetyTaskDisplayName };
+
+    return await this.sendPush({
+      to: receivers.push,
+      title: this.translationsService.t('notifications.PUSH_TITLE_PTP_LATE_ARRIVAL_FOREMAN', { lang, args }),
+      message: this.translationsService.t('notifications.PUSH_MESSAGE_PTP_LATE_ARRIVAL_FOREMAN', { lang, args }),
+      data: {
+        openScreen: PushNotificationLandingScreen.PTP,
+        siteId,
+        quickFilterValue: PTPQuickFilter.TODAY,
+        analyticsNotificationType: ANALYTICS_NOTIFICATION_TYPE,
+      },
+    });
+  };
+}
+
+export { PtpLateArrivalForemanEventConsumer };
```

</details>

<details open>
<summary><code>nest-server/apps/notifications/src/queue/host/registry.ts</code> · modified · +2 −0</summary>

```diff
@@ -23,6 +23,7 @@ import { CompanySafetyReportEventConsumer } from '../../queue/consumers/companyS
 import { DailyIncompletedSafetyTaskReportEventConsumer } from '../../queue/consumers/dailyIncompletedSafetyTaskReport';
 import { WeeklyIncompletedToolboxReportEventConsumer } from '../../queue/consumers/weeklyIncompletedToolboxReport';
 import { DailyIncompletedSafetyTaskReportForemanEventConsumer } from '../../queue/consumers/dailyIncompletedSafetyTaskReportForeman';
+import { PtpLateArrivalForemanEventConsumer } from '../../queue/consumers/ptpLateArrivalForeman';
 import { SafetyIssueReportEventConsumer } from '../../queue/consumers/safetyIssueReportNotification';
 import { SafetyTaskUploadedEventConsumer } from '../consumers/safetyTaskUploaded';
 import { SendReminderToWorkerAboutSafetyTaskEventConsumer } from '../../queue/consumers/sendReminderToWorkerAboutSafetyTask';
@@ -84,6 +85,7 @@ notificationsConsumersRegistry.register(
   NotificationEvents.DAILY_INCOMPLETED_SAFETY_TASK_REPORT_FOREMAN,
   DailyIncompletedSafetyTaskReportForemanEventConsumer
 );
+notificationsConsumersRegistry.register(NotificationEvents.PTP_LATE_ARRIVAL_FOREMAN, PtpLateArrivalForemanEventConsumer);
 notificationsConsumersRegistry.register(
   NotificationEvents.WEEKLY_INCOMPLETED_TOOLBOX_REPORT_FOREMAN,
   WeeklyForemanIncompletedToolboxReportEventConsumer
```

</details>

<details open>
<summary><code>nest-server/apps/reports/src/domain/attendance-excel/attendance-excel.queries.ts</code> · modified · +3 −2</summary>

```diff
@@ -162,8 +162,9 @@ export const fetchAttendanceStatuses = async (
       AND attStat.reportDate < ?
       AND s.id IN (${placeholders})
       AND attStat.reportedByDevice IS NULL
-      AND (attStat.reportedBySystemReason = 'employee' 
-           OR attStat.reportedBySystemReason = 'manual' 
+      AND (attStat.reportedBySystemReason = 'employee'
+           OR attStat.reportedBySystemReason = 'manual'
+           OR attStat.reportedBySystemReason = 'add-participant'
            OR attStat.reportedBySystemReason IS NULL)
   `;
 
```

</details>

<details open>
<summary><code>nest-server/apps/reports/src/domain/attendance-excel/utils.spec.ts</code> · added · +16 −0</summary>

```diff
@@ -0,0 +1,16 @@
+import i18n from '@shared/general/i18n/i18n';
+import { getReportingMethodTitle } from './utils';
+
+describe('getReportingMethodTitle', () => {
+  it.each([null, 'manual', 'add-participant'])('manual override with reason %s → Manual', reason => {
+    expect(getReportingMethodTitle(true, reason)).toBe(i18n.t('Manual'));
+  });
+
+  it('manual override by employee → Worker Self-Report', () => {
+    expect(getReportingMethodTitle(true, 'employee')).toBe(i18n.t('Worker Self-Report'));
+  });
+
+  it('no manual override → AC', () => {
+    expect(getReportingMethodTitle(false, 'add-participant')).toBe(i18n.t('AC'));
+  });
+});
```

</details>

<details open>
<summary><code>nest-server/apps/reports/src/domain/attendance-excel/utils.ts</code> · modified · +2 −1</summary>

```diff
@@ -11,6 +11,7 @@ import {
 import { deserializeWorkerDocumentsConfiguration } from '@shared/safety/workers/workerDocumentsConfiguration';
 import { IAttendanceLogicSettings } from '@shared/safety/attendance/attendanceLogicSettings.types';
 import i18n from '@shared/general/i18n/i18n';
+import { ADD_PARTICIPANT_SYSTEM_REASON } from '@server-shared/attendance/singleTerminalStatus';
 
 export const formatDate = (date: DateOnly, isUsVersion = false): string => {
   const localization = isUsVersion ? LocalizationType.UNITED_STATES : LocalizationType.ISRAEL;
@@ -129,7 +130,7 @@ export const getAggregatedManualOverridesDictionary = (
 
 export const getReportingMethodTitle = (isManualOverride: boolean, reportedBySystemReason: string | null): string => {
   if (isManualOverride) {
-    if (!reportedBySystemReason || reportedBySystemReason === 'manual') {
+    if (!reportedBySystemReason || ['manual', ADD_PARTICIPANT_SYSTEM_REASON].includes(reportedBySystemReason)) {
       return i18n.t('Manual');
     } else if (reportedBySystemReason === 'employee') {
       return i18n.t('Worker Self-Report');
```

</details>

<details open>
<summary><code>nest-server/apps/safety-tasks/contracts/queue.ts</code> · modified · +6 −0</summary>

```diff
@@ -6,6 +6,7 @@ export const RUN_CONTENT_SUMMARY_GENERATION_JOB = 'RUN_CONTENT_SUMMARY_GENERATIO
 export const ENQUEUE_PERMIT_EXPIRY_NOTIFICATIONS = 'ENQUEUE_PERMIT_EXPIRY_NOTIFICATIONS';
 export const COMPUTE_SAFETY_TASKS_INSIGHTS_JOB = 'COMPUTE_SAFETY_TASKS_INSIGHTS_JOB';
 export const INIT_COMPANY_PERMIT_TYPE_DEFAULTS = 'INIT_COMPANY_PERMIT_TYPE_DEFAULTS';
+export const NOTIFY_PTP_LATE_ARRIVAL = 'NOTIFY_PTP_LATE_ARRIVAL';
 
 export type RunMeetingAnalysisPayload = {
   analysisId: string;
@@ -28,12 +29,17 @@ export type InitCompanyPermitTypeDefaultsPayload = {
   companyId: string;
 };
 
+export type NotifyPtpLateArrivalPayload = {
+  attendanceDailyId: string;
+};
+
 export type SafetyTasksJobTypes = {
   [RUN_MEETING_ANALYSIS_JOB]: TaskParams<RunMeetingAnalysisPayload>;
   [RUN_CONTENT_SUMMARY_GENERATION_JOB]: TaskParams<RunContentSummaryGenerationPayload>;
   [ENQUEUE_PERMIT_EXPIRY_NOTIFICATIONS]: Parameterless;
   [COMPUTE_SAFETY_TASKS_INSIGHTS_JOB]: TaskParams<ComputeSafetyTasksInsightsPayload>;
   [INIT_COMPANY_PERMIT_TYPE_DEFAULTS]: TaskParams<InitCompanyPermitTypeDefaultsPayload>;
+  [NOTIFY_PTP_LATE_ARRIVAL]: TaskParams<NotifyPtpLateArrivalPayload>;
 };
 
 export const insightsJobOptions = () => ({ attempts: 2, backoff: 5000 });
```

</details>

<details open>
<summary><code>nest-server/apps/safety-tasks/src/safety-tasks/data-access/attendance.dao.ts</code> · added · +50 −0</summary>

```diff
@@ -0,0 +1,50 @@
+import { Injectable } from '@nestjs/common';
+import { PrismaProvider } from '@app/common/prisma/prisma-provider';
+import { PrismaClient } from '@safety-tasks/shared/infrastructure/prisma/generated/client';
+
+@Injectable()
+export class AttendanceDao {
+  constructor(private readonly prismaProvider: PrismaProvider<PrismaClient>) {}
+
+  private get prisma() {
+    return this.prismaProvider.getPrisma();
+  }
+
+  async findAttendanceDaily(id: string) {
+    return this.prisma.attendanceDaily.findUnique({
+      where: { id },
+      select: {
+        day: true,
+        firstStartTime: true,
+        siteWorkActivityStatusEntity: {
+          select: {
+            id: true,
+            subcontractorId: true,
+            employeeEntity: { select: { id: true, firstName: true, lastName: true } },
+          },
+        },
+        siteEntity: {
+          select: {
+            id: true,
+            name: true,
+            timezone: true,
+            siteSettings: true,
+            companyEntity: { select: { companySettings: true } },
+          },
+        },
+      },
+    });
+  }
+
+  async findFirstAttendanceStatus(siteWorkActivityStatusId: string, filter: { status: string; reportDateFrom: Date; reportDateTo: Date }) {
+    return this.prisma.attendanceStatus.findFirst({
+      where: {
+        siteWorkActivityStatus: siteWorkActivityStatusId,
+        status: filter.status,
+        reportDate: { gte: filter.reportDateFrom, lt: filter.reportDateTo },
+      },
+      orderBy: { reportDate: 'asc' },
+      select: { reportedBySystemReason: true },
+    });
+  }
+}
```

</details>

<details open>
<summary><code>nest-server/apps/safety-tasks/src/safety-tasks/data-access/meeting.dao.ts</code> · modified · +5 −1</summary>

```diff
@@ -1,6 +1,6 @@
 import { Injectable } from '@nestjs/common';
 import { PrismaProvider } from '@app/common/prisma/prisma-provider';
-import { PrismaClient } from '@safety-tasks/shared/infrastructure/prisma/generated/client';
+import { Prisma, PrismaClient } from '@safety-tasks/shared/infrastructure/prisma/generated/client';
 import { SafetyTaskMeetingState } from '@shared/safety/safety-tasks/meetingStatus';
 import { SafetyTaskMeetingStatus } from '../domain/shared/statuses';
 
@@ -32,6 +32,10 @@ export class MeetingDao {
     });
   }
 
+  async findFirstMeeting(where: Prisma.SafetyTaskMeetingWhereInput) {
+    return this.prisma.safetyTaskMeeting.findFirst({ where, orderBy: { createdAt: 'asc' } });
+  }
+
   async findRecordingStoppedAt(recordingId: string): Promise<Date | null> {
     const recording = await this.prisma.recording.findUnique({ where: { id: recordingId }, select: { stoppedAt: true } });
     return recording?.stoppedAt ?? null;
```

</details>

<details open>
<summary><code>nest-server/apps/safety-tasks/src/safety-tasks/domain/notifications/safety-task-notifications.service.spec.ts</code> · modified · +233 −7</summary>

```diff
@@ -1,6 +1,9 @@
 import { Logger } from '@nestjs/common';
 import type { ConfigService } from '@nestjs/config';
+import { SafetyTaskNameOverride } from '@shared/general/company/companyConfiguration';
 import { LocalizationType } from '@shared/general/localization';
+import { SafetyTaskName } from '@shared/safety/safety-tasks/safetyTasks.types';
+import { getSafetyTaskName } from '@shared/safety/safety-tasks/safetyTasksConfiguration';
 import { RoleTypes } from '@shared/utils/permissions/types';
 import { WebSafetyTaskNotificationMode } from '@shared/safety/safety-tasks/safetyTasksConfiguration';
 import type { SiteContextDao } from '@safety-tasks/shared/data-access/site-context.dao';
@@ -8,6 +11,8 @@ import type { UrlShortenerApi } from '@safety-tasks/shared/infrastructure/url-sh
 import { NotificationEvents } from 'apps/notifications/contracts/events';
 import type { SafetyTaskDao } from '../../data-access/safety-task.dao';
 import type { SafetyTaskParticipantDao } from '../../data-access/safety-task-participant.dao';
+import type { AttendanceDao } from '../../data-access/attendance.dao';
+import type { MeetingDao } from '../../data-access/meeting.dao';
 import { ErrorCodes } from '../error-codes';
 
 let mockLocalization: LocalizationType = LocalizationType.UnitedStates;
@@ -16,6 +21,18 @@ jest.mock('../../queue/host/startup', () => ({
   enqueueNotificationTask: jest.fn(),
 }));
 
+jest.mock('@server-shared/localization/utils/queue', () => ({
+  runInSiteScopeById: jest.fn(() => async (action: () => Promise<unknown>) => action()),
+}));
+
+jest.mock('@server-shared/database/interfaces', () => ({
+  getDb: jest.fn(() => 'db'),
+}));
+
+jest.mock('@server-shared/safety-tasks/ptpLateArrival', () => ({
+  isPtpLateArrivalCandidate: jest.fn(),
+}));
+
 jest.mock('@server-shared/authentication/identity-data-provider', () => ({
   getIdentityData: jest.fn(),
 }));
@@ -26,6 +43,7 @@ jest.mock('@shared/localization/get-localization', () => ({
 
 import { enqueueNotificationTask } from '../../queue/host/startup';
 import { getIdentityData } from '@server-shared/authentication/identity-data-provider';
+import { isPtpLateArrivalCandidate } from '@server-shared/safety-tasks/ptpLateArrival';
 import { SafetyTaskNotificationsService } from './safety-task-notifications.service';
 
 const mockedEnqueue = enqueueNotificationTask as jest.Mock;
@@ -60,10 +78,53 @@ const makeTask = (overrides: Record<string, unknown> = {}) =>
     ...overrides,
   } as never);
 
+const TODAY = '2026-11-06';
+const NOW = new Date('2026-11-06T15:00:00.000Z');
+const ARRIVAL = new Date('2026-11-06T13:12:00.000Z');
+
+const makeAttendanceDaily = (overrides: Record<string, unknown> = {}, siteOverrides: Record<string, unknown> = {}) => ({
+  day: TODAY,
+  firstStartTime: '08:12',
+  siteWorkActivityStatusEntity: {
+    id: 'swas-1',
+    subcontractorId: 'subcontractor-1',
+    employeeEntity: { id: 'worker-employee-1', firstName: 'John', lastName: 'Doe' },
+  },
+  siteEntity: {
+    id: 'site-1',
+    name: 'Main site',
+    timezone: 'America/New_York',
+    siteSettings: JSON.stringify({ enablePtpMeetingRecording: true }),
+    companyEntity: { companySettings: null as string | null },
+    ...siteOverrides,
+  },
+  ...overrides,
+});
+
+const EXPECTED_FOREMAN_FILTER = {
+  anyOf: {
+    roleName: RoleTypes.SITE_MANAGER_PRESHIFT,
+    jobTitles: ['LABOR_FOREMAN', 'CONSTRUCTION_FOREMAN', 'GENERAL_FOREMAN', 'COMPETENT_PERSON'],
+    professionNames: ['RIGGING_FOREMAN'],
+  },
+};
+
+const makeForemanAssignment = (overrides: Record<string, unknown> = {}) => ({
+  managerEntity: {
+    id: 'foreman-user-1',
+    employee: 'foreman-employee-1',
+    pushTokens: [{ token: 'foreman-token-1' }],
+    employeeEntity: { sites: [{ C_presentOnSite: true }] },
+    ...overrides,
+  },
+});
+
 describe('SafetyTaskNotificationsService', () => {
   let safetyTaskDao: jest.Mocked<Pick<SafetyTaskDao, 'findWithSiteAndCompany'>>;
   let participantDao: jest.Mocked<Pick<SafetyTaskParticipantDao, 'listUnsignedWithEmployeeContacts' | 'findUnsignedWithEmployeeContacts'>>;
   let siteContextDao: jest.Mocked<Pick<SiteContextDao, 'findActiveManagerAssignments' | 'findSubcontractor'>>;
+  let attendanceDao: jest.Mocked<Pick<AttendanceDao, 'findAttendanceDaily' | 'findFirstAttendanceStatus'>>;
+  let meetingDao: jest.Mocked<Pick<MeetingDao, 'findFirstMeeting'>>;
   let urlShortener: jest.Mocked<Pick<UrlShortenerApi, 'getShortUrl'>>;
   let service: SafetyTaskNotificationsService;
 
@@ -75,9 +136,14 @@ describe('SafetyTaskNotificationsService', () => {
       findUnsignedWithEmployeeContacts: jest.fn().mockResolvedValue(makeParticipant()),
     };
     siteContextDao = {
-      findActiveManagerAssignments: jest.fn().mockResolvedValue([]),
+      findActiveManagerAssignments: jest.fn().mockResolvedValue([makeForemanAssignment()]),
       findSubcontractor: jest.fn().mockResolvedValue({ id: 'subcontractor-1', name: 'Acme Sub' }),
     };
+    attendanceDao = {
+      findAttendanceDaily: jest.fn().mockResolvedValue(makeAttendanceDaily()),
+      findFirstAttendanceStatus: jest.fn().mockResolvedValue({ reportedBySystemReason: null }),
+    };
+    meetingDao = { findFirstMeeting: jest.fn().mockResolvedValue({ id: 'meeting-1' }) };
     urlShortener = { getShortUrl: jest.fn().mockResolvedValue(SHORT_URL) };
     jest.mocked(getIdentityData).mockReturnValue({ userId: 'manager-user-1' } as never);
 
@@ -85,6 +151,8 @@ describe('SafetyTaskNotificationsService', () => {
       safetyTaskDao as unknown as SafetyTaskDao,
       participantDao as unknown as SafetyTaskParticipantDao,
       siteContextDao as unknown as SiteContextDao,
+      attendanceDao as unknown as AttendanceDao,
+      meetingDao as unknown as MeetingDao,
       urlShortener as unknown as UrlShortenerApi,
       { get: jest.fn().mockReturnValue(WORKERS_WEB_URL) } as unknown as ConfigService
     );
@@ -210,6 +278,8 @@ describe('SafetyTaskNotificationsService', () => {
         safetyTaskDao as unknown as SafetyTaskDao,
         participantDao as unknown as SafetyTaskParticipantDao,
         siteContextDao as unknown as SiteContextDao,
+        attendanceDao as unknown as AttendanceDao,
+        meetingDao as unknown as MeetingDao,
         urlShortener as unknown as UrlShortenerApi,
         { get: jest.fn().mockReturnValue(undefined) } as unknown as ConfigService
       );
@@ -310,14 +380,10 @@ describe('SafetyTaskNotificationsService', () => {
   });
 
   describe('remindForeman', () => {
-    it('asks for the limited site managers of that subcontractor on that site', async () => {
+    it('asks for limited access foremen, and full access foremen with a foreman title or profession', async () => {
       await service.remindForeman('task-1');
 
-      expect(siteContextDao.findActiveManagerAssignments).toHaveBeenCalledWith(
-        'site-1',
-        'subcontractor-1',
-        RoleTypes.SITE_MANAGER_PRESHIFT
-      );
+      expect(siteContextDao.findActiveManagerAssignments).toHaveBeenCalledWith('site-1', 'subcontractor-1', EXPECTED_FOREMAN_FILTER);
     });
 
     it('enqueues one push job per foreman, with that foreman tokens', async () => {
@@ -406,4 +472,164 @@ describe('SafetyTaskNotificationsService', () => {
       expect(siteContextDao.findActiveManagerAssignments).not.toHaveBeenCalled();
     });
   });
+
+  describe('notifyPtpLateArrival', () => {
+    beforeEach(() => {
+      jest.spyOn(Date, 'now').mockReturnValue(NOW.getTime());
+      jest.mocked(isPtpLateArrivalCandidate).mockResolvedValue(true);
+    });
+    afterEach(() => jest.restoreAllMocks());
+
+    it('no push and no attendance read when the row is not a candidate', async () => {
+      jest.mocked(isPtpLateArrivalCandidate).mockResolvedValue(false);
+
+      await service.notifyPtpLateArrival('daily-1');
+
+      expect(isPtpLateArrivalCandidate).toHaveBeenCalledWith('db', 'daily-1');
+      expect(attendanceDao.findAttendanceDaily).not.toHaveBeenCalled();
+      expect(mockedEnqueue).not.toHaveBeenCalled();
+    });
+
+    it('sends one push to the present foremen with a per worker per day job id', async () => {
+      await service.notifyPtpLateArrival('daily-1');
+
+      expect(mockedEnqueue).toHaveBeenCalledTimes(1);
+      expect(mockedEnqueue).toHaveBeenCalledWith(
+        NotificationEvents.PTP_LATE_ARRIVAL_FOREMAN,
+        {
+          receivers: { push: ['foreman-token-1'] },
+          data: {
+            siteId: 'site-1',
+            siteName: 'Main site',
+            subcontractorName: 'Acme Sub',
+            employeeName: 'John Doe',
+            safetyTaskDisplayName: expect.any(String),
+          },
+        },
+        { jobId: `ptp-late-arrival:site-1:swas-1:${TODAY}` }
+      );
+    });
+
+    it('reads the started meeting of the contractor before the end of the arrival minute', async () => {
+      await service.notifyPtpLateArrival('daily-1');
+
+      expect(meetingDao.findFirstMeeting).toHaveBeenCalledWith({
+        status: { in: ['ACTIVE', 'ENDED', 'CONDUCTED'] },
+        createdAt: { lt: new Date(ARRIVAL.getTime() + 60_000) },
+        safetyTaskEntity: { site: 'site-1', subcontractor: 'subcontractor-1', type: 'PTP', isDeleted: false, relatedDate: TODAY },
+      });
+    });
+
+    it('reads PRESENT rows in the arrival minute', async () => {
+      await service.notifyPtpLateArrival('daily-1');
+
+      expect(attendanceDao.findFirstAttendanceStatus).toHaveBeenCalledWith('swas-1', {
+        status: 'PRESENT',
+        reportDateFrom: ARRIVAL,
+        reportDateTo: new Date(ARRIVAL.getTime() + 60_000),
+      });
+    });
+
+    it('asks for limited access foremen, and full access foremen with a foreman title or profession', async () => {
+      await service.notifyPtpLateArrival('daily-1');
+
+      expect(siteContextDao.findActiveManagerAssignments).toHaveBeenCalledWith('site-1', 'subcontractor-1', EXPECTED_FOREMAN_FILTER);
+    });
+
+    it.each([
+      ['row is missing', null],
+      ['firstStartTime is null', makeAttendanceDaily({ firstStartTime: null })],
+    ])('no push when %s', async (_, attendanceDaily) => {
+      attendanceDao.findAttendanceDaily.mockResolvedValue(attendanceDaily as never);
+
+      await expect(service.notifyPtpLateArrival('daily-1')).resolves.toBeUndefined();
+      expect(mockedEnqueue).not.toHaveBeenCalled();
+    });
+
+    it('uses the site local day near UTC midnight', async () => {
+      jest.spyOn(Date, 'now').mockReturnValue(new Date('2026-11-07T03:00:00.000Z').getTime());
+      attendanceDao.findAttendanceDaily.mockResolvedValue(makeAttendanceDaily({ firstStartTime: '21:30' }) as never);
+      meetingDao.findFirstMeeting.mockResolvedValue({ id: 'meeting-1' } as never);
+
+      await service.notifyPtpLateArrival('daily-1');
+
+      expect(mockedEnqueue).toHaveBeenCalledTimes(1);
+    });
+
+    it('no push and no attendance status read when no meeting started before arrival', async () => {
+      meetingDao.findFirstMeeting.mockResolvedValue(null);
+
+      await service.notifyPtpLateArrival('daily-1');
+
+      expect(attendanceDao.findFirstAttendanceStatus).not.toHaveBeenCalled();
+      expect(mockedEnqueue).not.toHaveBeenCalled();
+    });
+
+    it.each(['add-participant', 'auto-present'])('no push when presence started by reason %s', async reason => {
+      attendanceDao.findFirstAttendanceStatus.mockResolvedValue({ reportedBySystemReason: reason });
+
+      await service.notifyPtpLateArrival('daily-1');
+
+      expect(mockedEnqueue).not.toHaveBeenCalled();
+    });
+
+    it.each(['manual', null])('push when presence started by reason %s', async reason => {
+      attendanceDao.findFirstAttendanceStatus.mockResolvedValue({ reportedBySystemReason: reason });
+
+      await service.notifyPtpLateArrival('daily-1');
+
+      expect(mockedEnqueue).toHaveBeenCalledTimes(1);
+    });
+
+    it('push when no PRESENT row is in the arrival minute', async () => {
+      attendanceDao.findFirstAttendanceStatus.mockResolvedValue(null);
+
+      await service.notifyPtpLateArrival('daily-1');
+
+      expect(mockedEnqueue).toHaveBeenCalledTimes(1);
+    });
+
+    it('filters out foremen who are not present, the worker, and duplicates', async () => {
+      siteContextDao.findActiveManagerAssignments.mockResolvedValue([
+        makeForemanAssignment(),
+        makeForemanAssignment(),
+        makeForemanAssignment({
+          id: 'absent-user',
+          pushTokens: [{ token: 'absent-token' }],
+          employeeEntity: { sites: [{ C_presentOnSite: false }] },
+        }),
+        makeForemanAssignment({
+          id: 'no-employee-user',
+          pushTokens: [{ token: 'no-employee-token' }],
+          employee: null,
+          employeeEntity: null,
+        }),
+        makeForemanAssignment({ id: 'worker-user', employee: 'worker-employee-1', pushTokens: [{ token: 'worker-token' }] }),
+      ] as never);
+
+      await service.notifyPtpLateArrival('daily-1');
+
+      expect(mockedEnqueue.mock.calls[0][1].receivers.push).toEqual(['foreman-token-1']);
+    });
+
+    it('no push when no recipient has a push token', async () => {
+      siteContextDao.findActiveManagerAssignments.mockResolvedValue([makeForemanAssignment({ pushTokens: [] })] as never);
+
+      await service.notifyPtpLateArrival('daily-1');
+
+      expect(mockedEnqueue).not.toHaveBeenCalled();
+    });
+
+    it('uses the company custom PTP label', async () => {
+      attendanceDao.findAttendanceDaily.mockResolvedValue(
+        makeAttendanceDaily({}, { companyEntity: { companySettings: JSON.stringify({ customSafetyTaskLabels: { PTP: 'JSA' } }) } }) as never
+      );
+
+      await service.notifyPtpLateArrival('daily-1');
+
+      const ptpWithJsaLabel = getSafetyTaskName(SafetyTaskName.PTP, false, { [SafetyTaskName.PTP]: SafetyTaskNameOverride.JSA });
+      expect(mockedEnqueue.mock.calls[0][1].data.safetyTaskDisplayName).toBe(ptpWithJsaLabel);
+      expect(ptpWithJsaLabel).not.toBe(getSafetyTaskName(SafetyTaskName.PTP));
+    });
+  });
 });
```

</details>

<details open>
<summary><code>nest-server/apps/safety-tasks/src/safety-tasks/domain/notifications/safety-task-notifications.service.ts</code> · modified · +125 −5</summary>

```diff
@@ -2,21 +2,33 @@ import { ServiceError } from '@app/common/service-error/service-error';
 import { Injectable, Logger } from '@nestjs/common';
 import { ConfigService } from '@nestjs/config';
 import { getIdentityData } from '@server-shared/authentication/identity-data-provider';
+import { ADD_PARTICIPANT_SYSTEM_REASON, AUTO_PRESENT_SYSTEM_REASON } from '@server-shared/attendance/singleTerminalStatus';
+import { getDb } from '@server-shared/database/interfaces';
+import { runInSiteScopeById } from '@server-shared/localization/utils/queue';
+import { isPtpLateArrivalCandidate } from '@server-shared/safety-tasks/ptpLateArrival';
 import { TaskInput } from '@server-shared/tasks-queue/queue-definitions';
 import { deserializeCompanyConfiguration } from '@shared/general/company/companyConfiguration';
+import { MINUTE_IN_MS } from '@shared/general/consts';
 import { LocalizationType } from '@shared/general/localization';
+import { EmployeeProfessionsUS } from '@shared/general/professions/professions.consts';
+import { AttendanceStatusOptions, ManagerJobTitle } from '@shared/prisma-enums';
 import { SafetyTaskName } from '@shared/safety/safety-tasks/safetyTasks.types';
 import { getSafetyTaskName, WebSafetyTaskNotificationMode } from '@shared/safety/safety-tasks/safetyTasksConfiguration';
 import { generateTaskAccessLink, getSafetyTaskTypeForLink } from '@shared/safety/workers/web-workers-link-config';
-import { DateOnly } from '@shared/utils/date-only';
+import { DateOnly, TimeOnly, timestampAtLocalTime } from '@shared/utils/date-only';
+import { Timezone } from '@shared/utils/getTimezoneByLocalization';
 import { RoleTypes } from '@shared/utils/permissions/types';
-import { SiteContextDao } from '@safety-tasks/shared/data-access/site-context.dao';
+import { ManagerAssignmentRow, SiteContextDao } from '@safety-tasks/shared/data-access/site-context.dao';
 import { UrlShortenerApi } from '@safety-tasks/shared/infrastructure/url-shortener.api';
 import { NotificationEvents, NotificationsQueueDefinition } from 'apps/notifications/contracts/events';
+import { uniq, uniqBy } from 'lodash';
+import { AttendanceDao } from '../../data-access/attendance.dao';
+import { MeetingDao } from '../../data-access/meeting.dao';
 import { SafetyTaskDao, SafetyTaskWithSiteAndCompany } from '../../data-access/safety-task.dao';
 import { SafetyTaskParticipantDao, UnsignedParticipantWithContacts } from '../../data-access/safety-task-participant.dao';
 import { enqueueNotificationTask } from '../../queue/host/startup';
 import { ErrorCodes } from '../error-codes';
+import { SafetyTaskMeetingStatus } from '../shared/statuses';
 
 type WorkerReminderInput = TaskInput<NotificationsQueueDefinition['SEND_REMINDER_TO_WORKER_ABOUT_SAFETY_TASK']>;
 type WebPushSubscription = WorkerReminderInput['receivers']['webPush'][number];
@@ -28,6 +40,19 @@ export interface NotifyUploadedOptions {
   submittedByUserId: string | undefined;
 }
 
+const FOREMAN_JOB_TITLES: string[] = [
+  ManagerJobTitle.LaborForeman,
+  ManagerJobTitle.ConstructionForeman,
+  ManagerJobTitle.GeneralForeman,
+  ManagerJobTitle.CompetentPerson,
+];
+const FOREMAN_PROFESSION_NAMES: string[] = [EmployeeProfessionsUS.RIGGING_FOREMAN];
+const STARTED_MEETING_STATUSES: string[] = [
+  SafetyTaskMeetingStatus.ACTIVE,
+  SafetyTaskMeetingStatus.ENDED,
+  SafetyTaskMeetingStatus.CONDUCTED,
+];
+
 @Injectable()
 export class SafetyTaskNotificationsService {
   private readonly logger = new Logger(SafetyTaskNotificationsService.name);
@@ -36,6 +61,8 @@ export class SafetyTaskNotificationsService {
     private readonly safetyTaskDao: SafetyTaskDao,
     private readonly participantDao: SafetyTaskParticipantDao,
     private readonly siteContextDao: SiteContextDao,
+    private readonly attendanceDao: AttendanceDao,
+    private readonly meetingDao: MeetingDao,
     private readonly urlShortener: UrlShortenerApi,
     private readonly configService: ConfigService
   ) {}
@@ -96,13 +123,13 @@ export class SafetyTaskNotificationsService {
       return 0;
     }
 
-    const [assignments, subcontractor] = await Promise.all([
-      this.siteContextDao.findActiveManagerAssignments(task.siteEntity.id, task.subcontractor, RoleTypes.SITE_MANAGER_PRESHIFT),
+    const [foremen, subcontractor] = await Promise.all([
+      this.getForemenForNotifications(task.siteEntity.id, task.subcontractor),
       this.siteContextDao.findSubcontractor(task.subcontractor),
     ]);
 
     const pushTokensByManager = new Map<string, string[]>();
-    for (const { managerEntity: manager } of assignments) {
+    for (const manager of foremen) {
       const pushTokens = manager.pushTokens.map(pushToken => pushToken.token);
       if (pushTokens.length) {
         pushTokensByManager.set(manager.id, pushTokens);
@@ -131,6 +158,99 @@ export class SafetyTaskNotificationsService {
     return pushTokensByManager.size;
   }
 
+  public async notifyPtpLateArrival(attendanceDailyId: string): Promise<void> {
+    const shouldNotify = await isPtpLateArrivalCandidate(getDb(), attendanceDailyId);
+    if (!shouldNotify) {
+      return;
+    }
+
+    const attendanceDaily = await this.attendanceDao.findAttendanceDaily(attendanceDailyId);
+
+    if (!attendanceDaily?.firstStartTime) {
+      return;
+    }
+
+    const { siteEntity: site, siteWorkActivityStatusEntity: siteWorkActivityStatus } = attendanceDaily;
+    const day = attendanceDaily.day as DateOnly;
+    const timezone = site.timezone as Timezone;
+
+    const subcontractorId = siteWorkActivityStatus.subcontractorId;
+    const arrivalTime = timestampAtLocalTime(day, attendanceDaily.firstStartTime as TimeOnly, timezone);
+
+    const startedMeeting = await this.meetingDao.findFirstMeeting({
+      status: { in: STARTED_MEETING_STATUSES },
+      createdAt: { lt: new Date(arrivalTime + MINUTE_IN_MS) },
+      safetyTaskEntity: { site: site.id, subcontractor: subcontractorId, type: SafetyTaskName.PTP, isDeleted: false, relatedDate: day },
+    });
+
+    if (!startedMeeting || (await this.isSkipByPresenceReason(siteWorkActivityStatus.id, arrivalTime))) {
+      return;
+    }
+
+    const [foremen, subcontractor] = await Promise.all([
+      this.getForemenForNotifications(site.id, subcontractorId),
+      this.siteContextDao.findSubcontractor(subcontractorId),
+    ]);
+
+    const worker = siteWorkActivityStatus.employeeEntity;
+    const isPresentForemanOtherThanWorker = (manager: ManagerAssignmentRow['managerEntity']) => {
+      const isWorker = manager.employee === worker.id;
+      const isPresentOnSite = manager.employeeEntity?.sites.some(foremanSite => foremanSite.C_presentOnSite) ?? false;
+      return !isWorker && isPresentOnSite;
+    };
+    const presentForemen = foremen.filter(isPresentForemanOtherThanWorker);
+    const pushTokens = uniq(presentForemen.flatMap(manager => manager.pushTokens.map(pushToken => pushToken.token)));
+
+    if (!pushTokens.length) {
+      return;
+    }
+
+    const customLabels = deserializeCompanyConfiguration(site.companyEntity.companySettings).customSafetyTaskLabels;
+
+    await runInSiteScopeById(site.id)(() =>
+      enqueueNotificationTask(
+        NotificationEvents.PTP_LATE_ARRIVAL_FOREMAN,
+        {
+          receivers: { push: pushTokens },
+          data: {
+            siteId: site.id,
+            siteName: site.name,
+            subcontractorName: subcontractor?.name ?? '',
+            employeeName: `${worker.firstName} ${worker.lastName}`,
+            safetyTaskDisplayName: getSafetyTaskName(SafetyTaskName.PTP, false, customLabels),
+          },
+        },
+        { jobId: `ptp-late-arrival:${site.id}:${siteWorkActivityStatus.id}:${day}` }
+      )
+    );
+  }
+
+  private async isSkipByPresenceReason(siteWorkActivityStatusId: string, arrivalTime: number): Promise<boolean> {
+    const firstPresentRow = await this.attendanceDao.findFirstAttendanceStatus(siteWorkActivityStatusId, {
+      status: AttendanceStatusOptions.Present,
+      reportDateFrom: new Date(arrivalTime),
+      reportDateTo: new Date(arrivalTime + MINUTE_IN_MS),
+    });
+
+    const skippedPresenceReasons = [ADD_PARTICIPANT_SYSTEM_REASON, AUTO_PRESENT_SYSTEM_REASON];
+    return skippedPresenceReasons.includes(firstPresentRow?.reportedBySystemReason ?? '');
+  }
+
+  private async getForemenForNotifications(siteId: string, subcontractorId: string) {
+    const assignments = await this.siteContextDao.findActiveManagerAssignments(siteId, subcontractorId, {
+      anyOf: {
+        roleName: RoleTypes.SITE_MANAGER_PRESHIFT,
+        jobTitles: FOREMAN_JOB_TITLES,
+        professionNames: FOREMAN_PROFESSION_NAMES,
+      },
+    });
+
+    return uniqBy(
+      assignments.map(assignment => assignment.managerEntity),
+      'id'
+    );
+  }
+
   private async findTask(safetyTaskId: string): Promise<SafetyTaskWithSiteAndCompany> {
     const task = await this.safetyTaskDao.findWithSiteAndCompany(safetyTaskId);
 
```

</details>

<details open>
<summary><code>nest-server/apps/safety-tasks/src/safety-tasks/queue/consumers/ptp-late-arrival.consumer.ts</code> · added · +16 −0</summary>

```diff
@@ -0,0 +1,16 @@
+import { Injectable, Logger, Scope } from '@nestjs/common';
+import { NestConsumer } from '@app/common/queues/nest-consumer-adapter';
+import { NotifyPtpLateArrivalPayload } from 'apps/safety-tasks/contracts/queue';
+import { SafetyTaskNotificationsService } from '../../domain/notifications/safety-task-notifications.service';
+
+@Injectable({ scope: Scope.TRANSIENT })
+export class PtpLateArrivalConsumer implements NestConsumer<NotifyPtpLateArrivalPayload> {
+  private readonly logger = new Logger(PtpLateArrivalConsumer.name);
+
+  constructor(private readonly service: SafetyTaskNotificationsService) {}
+
+  public consume = async (payload: NotifyPtpLateArrivalPayload) => {
+    this.logger.log(`Checking PTP late arrival for attendanceDaily=${payload.attendanceDailyId}`);
+    await this.service.notifyPtpLateArrival(payload.attendanceDailyId);
+  };
+}
```

</details>

<details open>
<summary><code>nest-server/apps/safety-tasks/src/safety-tasks/queue/host/registry.ts</code> · modified · +3 −0</summary>

```diff
@@ -6,12 +6,14 @@ import {
   ENQUEUE_PERMIT_EXPIRY_NOTIFICATIONS,
   COMPUTE_SAFETY_TASKS_INSIGHTS_JOB,
   INIT_COMPANY_PERMIT_TYPE_DEFAULTS,
+  NOTIFY_PTP_LATE_ARRIVAL,
 } from 'apps/safety-tasks/contracts/queue';
 import { MeetingAnalysisConsumer } from '../consumers/meeting-analysis.consumer';
 import { ContentSummaryConsumer } from '../consumers/content-summary.consumer';
 import { EnqueuePermitExpiryNotificationsConsumer } from '../consumers/enqueue-permit-expiry-notifications.consumer';
 import { ComputeSafetyTasksInsightsConsumer } from '../consumers/compute-safety-tasks-insights.consumer';
 import { InitCompanyPermitTypeDefaultsConsumer } from '../consumers/init-company-permit-type-defaults.consumer';
+import { PtpLateArrivalConsumer } from '../consumers/ptp-late-arrival.consumer';
 
 const safetyTasksConsumersRegistry = new NestQueueConsumers<SafetyTasksJobTypes>();
 
@@ -20,5 +22,6 @@ safetyTasksConsumersRegistry.register(RUN_CONTENT_SUMMARY_GENERATION_JOB, Conten
 safetyTasksConsumersRegistry.register(ENQUEUE_PERMIT_EXPIRY_NOTIFICATIONS, EnqueuePermitExpiryNotificationsConsumer);
 safetyTasksConsumersRegistry.register(COMPUTE_SAFETY_TASKS_INSIGHTS_JOB, ComputeSafetyTasksInsightsConsumer);
 safetyTasksConsumersRegistry.register(INIT_COMPANY_PERMIT_TYPE_DEFAULTS, InitCompanyPermitTypeDefaultsConsumer);
+safetyTasksConsumersRegistry.register(NOTIFY_PTP_LATE_ARRIVAL, PtpLateArrivalConsumer);
 
 export { safetyTasksConsumersRegistry };
```

</details>

<details open>
<summary><code>nest-server/apps/safety-tasks/src/safety-tasks/safety-tasks.module.ts</code> · modified · +4 −0</summary>

```diff
@@ -51,6 +51,7 @@ import { SafetyTaskActivityTemplateDao } from './data-access/safety-task-activit
 import { TemplateCompanyDao } from './data-access/template-company.dao';
 import { MeetingAnalysisDao } from './data-access/meeting-analysis.dao';
 import { MeetingDao } from './data-access/meeting.dao';
+import { AttendanceDao } from './data-access/attendance.dao';
 import { ContentSummaryDao } from './data-access/content-summary.dao';
 import { PlanningQualityDao } from './data-access/planning-quality.dao';
 import { AiJobResultDao } from './data-access/ai-job-result.dao';
@@ -63,6 +64,7 @@ import { AudioServiceModule } from './domain/meeting/audio-service/audio-service
 import { MeetingAnalysisConsumer } from './queue/consumers/meeting-analysis.consumer';
 import { ContentSummaryConsumer } from './queue/consumers/content-summary.consumer';
 import { ComputeSafetyTasksInsightsConsumer } from './queue/consumers/compute-safety-tasks-insights.consumer';
+import { PtpLateArrivalConsumer } from './queue/consumers/ptp-late-arrival.consumer';
 import { TemplatesApi } from '@safety-tasks/shared/infrastructure/templates-api.service';
 import { UrlShortenerApi } from '@safety-tasks/shared/infrastructure/url-shortener.api';
 import { SiteContextDao } from '@safety-tasks/shared/data-access/site-context.dao';
@@ -129,6 +131,7 @@ const prismaModule = PrismaModule.register(PrismaClient);
     TemplateCompanyDao,
     MeetingAnalysisDao,
     MeetingDao,
+    AttendanceDao,
     ContentSummaryDao,
     PlanningQualityDao,
     AiJobResultDao,
@@ -141,6 +144,7 @@ const prismaModule = PrismaModule.register(PrismaClient);
     MeetingAnalysisConsumer,
     ContentSummaryConsumer,
     ComputeSafetyTasksInsightsConsumer,
+    PtpLateArrivalConsumer,
     TemplatesApi,
     UrlShortenerApi,
     SafetyTaskEntityHistoryDao,
```

</details>

<details open>
<summary><code>nest-server/apps/safety-tasks/src/shared/data-access/site-context.dao.spec.ts</code> · modified · +26 −12</summary>

```diff
@@ -46,31 +46,45 @@ describe('SiteContextDao#findActiveManagerAssignments', () => {
     dao = new SiteContextDao(prismaProvider as unknown as PrismaProvider<never>);
   });
 
-  it('keeps the active assignments of that subcontractor held by non-system managers with the role on that site', async () => {
-    await dao.findActiveManagerAssignments('site-1', 'subcontractor-1', RoleTypes.SITE_MANAGER_PRESHIFT);
+  const filter = {
+    anyOf: {
+      roleName: RoleTypes.SITE_MANAGER_PRESHIFT,
+      jobTitles: ['LABOR_FOREMAN'],
+      professionNames: ['RIGGING_FOREMAN'],
+    },
+  };
+
+  it('keeps active assignments of non-system managers matching the role, a job title or a profession', async () => {
+    await dao.findActiveManagerAssignments('site-1', 'subcontractor-1', filter);
 
     expect(managerAssignmentFindMany.mock.calls[0][0].where).toEqual({
       site: 'site-1',
       subcontractor: 'subcontractor-1',
       active: true,
-      managerEntity: {
-        isSystem: false,
-        entityRoles: {
-          some: {
-            entityType: EntityTypes.SITE,
-            entityId: 'site-1',
-            roleName: RoleTypes.SITE_MANAGER_PRESHIFT,
-            OR: [{ isDeleted: null }, { isDeleted: false }],
+      managerEntity: { isSystem: false },
+      OR: [
+        {
+          managerEntity: {
+            entityRoles: {
+              some: {
+                entityType: EntityTypes.SITE,
+                entityId: 'site-1',
+                roleName: RoleTypes.SITE_MANAGER_PRESHIFT,
+                OR: [{ isDeleted: null }, { isDeleted: false }],
+              },
+            },
           },
         },
-      },
+        { jobTitle: { in: ['LABOR_FOREMAN'] } },
+        { managerEntity: { employeeEntity: { professions: { some: { name: { in: ['RIGGING_FOREMAN'] } } } } } },
+      ],
     });
   });
 
   it('returns the rows with their push tokens', async () => {
     managerAssignmentFindMany.mockResolvedValue([{ managerEntity: { id: 'manager-1', pushTokens: [{ token: 'token-a' }] } }]);
 
-    expect(await dao.findActiveManagerAssignments('site-1', 'subcontractor-1', RoleTypes.SITE_MANAGER_PRESHIFT)).toEqual([
+    expect(await dao.findActiveManagerAssignments('site-1', 'subcontractor-1', filter)).toEqual([
       { managerEntity: { id: 'manager-1', pushTokens: [{ token: 'token-a' }] } },
     ]);
   });
```

</details>

<details open>
<summary><code>nest-server/apps/safety-tasks/src/shared/data-access/site-context.dao.ts</code> · modified · +30 −11</summary>

```diff
@@ -112,26 +112,45 @@ export class SiteContextDao {
     return user?.role === Role.COMPANY_MANAGER || companyManagerRolesCount > 0;
   }
 
-  findActiveManagerAssignments(siteId: string, subcontractorId: string, roleName: string) {
+  findActiveManagerAssignments(
+    siteId: string,
+    subcontractorId: string,
+    filter: { anyOf: { roleName: string; jobTitles: string[]; professionNames: string[] } }
+  ) {
+    const { roleName, jobTitles, professionNames } = filter.anyOf;
+
     return this.prismaProvider.getPrisma().managerAssignment.findMany({
       where: {
         site: siteId,
         subcontractor: subcontractorId,
         active: true,
-        managerEntity: {
-          isSystem: false,
-          entityRoles: {
-            some: {
-              entityType: EntityTypes.SITE,
-              entityId: siteId,
-              roleName,
-              OR: [{ isDeleted: null }, { isDeleted: false }],
+        managerEntity: { isSystem: false },
+        OR: [
+          {
+            managerEntity: {
+              entityRoles: {
+                some: {
+                  entityType: EntityTypes.SITE,
+                  entityId: siteId,
+                  roleName,
+                  OR: [{ isDeleted: null }, { isDeleted: false }],
+                },
+              },
             },
           },
-        },
+          { jobTitle: { in: jobTitles } },
+          { managerEntity: { employeeEntity: { professions: { some: { name: { in: professionNames } } } } } },
+        ],
       },
       select: {
-        managerEntity: { select: { id: true, pushTokens: { select: { token: true } } } },
+        managerEntity: {
+          select: {
+            id: true,
+            employee: true,
+            pushTokens: { select: { token: true } },
+            employeeEntity: { select: { sites: { where: { site: siteId }, select: { C_presentOnSite: true } } } },
+          },
+        },
       },
     });
   }
```

</details>

<details>
<summary><code>nest-server/apps/safety-tasks/src/shared/infrastructure/prisma/generated/client.ts</code> · modified · +10 −0 · generated</summary>

```diff
@@ -89,6 +89,16 @@ export type Employee = Prisma.EmployeeModel
  * 
  */
 export type SiteWorkActivityStatus = Prisma.SiteWorkActivityStatusModel
+/**
+ * Model AttendanceDaily
+ * 
+ */
+export type AttendanceDaily = Prisma.AttendanceDailyModel
+/**
+ * Model AttendanceStatus
+ * 
+ */
+export type AttendanceStatus = Prisma.AttendanceStatusModel
 /**
  * Model Profession
  * 
```

</details>

<details>
<summary><code>nest-server/apps/safety-tasks/src/shared/infrastructure/prisma/generated/internal/class.ts</code> · modified · +23 −3 · generated</summary>

````diff
@@ -52,8 +52,8 @@ const config: runtime.GetPrismaClientConfig = {
       }
     }
   },
-  "inlineSchema": "datasource db {\n  provider = \"mysql\"\n  url      = env(\"DATABASE_URL\")\n}\n\ngenerator client {\n  provider     = \"prisma-client\"\n  engineType   = \"client\"\n  runtime      = \"nodejs\"\n  moduleFormat = \"cjs\"\n  output       = \"./generated\"\n}\n\nenum Role {\n  ADMIN\n  COMPANY_MANAGER\n  PROJECT_MANAGER\n  SITE_MANAGER\n  BACKOFFICE\n  SUBCONTRACTOR\n  INSPECTOR\n  NONE\n}\n\nmodel SafetyTaskMeeting {\n  id                   String                         @id @default(cuid()) @db.Char(25)\n  createdAt            DateTime                       @default(now())\n  updatedAt            DateTime                       @updatedAt\n  safetyTask           String                         @db.Char(25)\n  safetyTaskEntity     SafetyTask                     @relation(fields: [safetyTask], references: [id])\n  contentSummary       String?                        @db.Char(25)\n  contentSummaryEntity SafetyTaskContentSummary?      @relation(\"MeetingToContentSummary\", fields: [contentSummary], references: [id])\n  recordingId          String?                        @unique @db.VarChar(191)\n  status               String                         @db.VarChar(191)\n  // The user who recorded the meeting, captured from the authenticated request at meeting creation.\n  recordedBy           String?                        @db.Char(25)\n  durationMs           Int?\n  // Set only on the task's current meeting (latest non-cancelled); null on the others.\n  meetingState         String?                        @db.MediumText\n  participants         SafetyTaskMeetingParticipant[]\n  scores               SafetyTaskMeetingScore[]\n  analyses             SafetyTaskMeetingAnalysis[]\n}\n\n// Sparse extension table — one row per participant only when meeting-specific data exists.\n// Base participant list comes from SafetyTaskParticipant on the safety task.\n// Rows are created by the analysis pipeline, not at meeting start.\nmodel SafetyTaskMeetingParticipant {\n  id                    String                @id @default(cuid()) @db.Char(25)\n  createdAt             DateTime              @default(now())\n  meeting               String                @db.Char(25)\n  meetingEntity         SafetyTaskMeeting     @relation(fields: [meeting], references: [id])\n  safetyTaskParticipant String                @db.Char(25)\n  participantEntity     SafetyTaskParticipant @relation(fields: [safetyTaskParticipant], references: [id])\n\n  @@unique([meeting, safetyTaskParticipant])\n}\n\nmodel SafetyTaskActivity {\n  id                     String                       @id @default(cuid()) @db.Char(25)\n  createdAt              DateTime                     @default(now())\n  updatedAt              DateTime                     @updatedAt\n  name                   String                       @db.MediumText\n  isActive               Boolean                      @default(true)\n  isDeleted              Boolean                      @default(false)\n  relatedSafetyTaskTypes Json                         @db.Json\n  company                String                       @db.Char(25)\n  companyEntity          Company                      @relation(fields: [company], references: [id])\n  searchable             String                       @map(\"_searchable\") @db.Text\n  activityTemplates      SafetyTaskActivityTemplate[]\n}\n\n// M:N link between activities and templates. templateId is owned by the templates service\n// Product rule: at most one active template per activity (enforced in write scripts/services).\nmodel SafetyTaskActivityTemplate {\n  id             String             @id @default(cuid()) @db.Char(25)\n  activityId     String             @db.Char(25)\n  activityEntity SafetyTaskActivity @relation(fields: [activityId], references: [id])\n  templateId     String             @db.Char(25)\n\n  @@index([activityId])\n  @@index([templateId])\n}\n\n// ── Legacy read-only mirrors ──────────────────────────────────────────────────\n// All models below are owned by the legacy server (server/prisma).\n// Migrations are managed by Prisma 1 — do not add these models to any migration here.\n\nmodel User {\n  id                String  @id @unique(map: \"id_UNIQUE\") @db.Char(25)\n  firstName         String?\n  lastName          String?\n  profileImageUrlId String?\n  jobTitle          String?\n  phone             String?\n  email             String?\n\n  subcontractor       String?                  @db.Char(25)\n  subcontractorEntity SubcontractorAssignment? @relation(fields: [subcontractor], references: [id])\n\n  pushTokens         PushToken[]\n  managerAssignments ManagerAssignment[]\n  entityRoles        EntityRole[]\n  role               Role?               @default(NONE)\n  isActive           Boolean?            @default(true)\n\n  isSystem Boolean @default(false)\n\n  company       String?  @db.Char(25)\n  companyEntity Company? @relation(fields: [company], references: [id])\n\n  heldPermits            Permit[]                @relation(\"PermitHolder\")\n  approvedPermits        Permit[]                @relation(\"PermitApprover\")\n  createdPermits         Permit[]                @relation(\"PermitCreator\")\n  createdSafetyForms     SafetyForm[]            @relation(\"SafetyFormCreatedBy\")\n  completedSafetyForms   SafetyForm[]            @relation(\"SafetyFormCompletedBy\")\n  reportedWorkIncidents  WorkIncident[]          @relation(\"WorkIncidentReportedBy\")\n  createdSafetyTasks     SafetyTask[]            @relation(\"SafetyTaskCreatedBy\")\n  submittedSafetyTasks   SafetyTask[]            @relation(\"SafetyTaskSubmittedBy\")\n  employee               String?                 @db.Char(25)\n  employeeEntity         Employee?               @relation(\"UserEmployee\", fields: [employee], references: [id])\n  confirmedParticipants  SafetyTaskParticipant[] @relation(\"SafetyTaskParticipantConfirmedByUser\")\n  safetyTaskParticipants SafetyTaskParticipant[] @relation(\"SafetyTaskParticipantUser\")\n  createdPermitTypeRules PermitTypeRule[]        @relation(\"PermitTypeRuleCreatedBy\")\n  createdConfigRevisions ConfigRevision[]        @relation(\"ConfigRevisionCreatedBy\")\n}\n\nmodel SafetyTask {\n  id                  String                      @id @db.Char(25)\n  createdAt           DateTime\n  updatedAt           DateTime\n  lastSubmittedAt     DateTime?\n  type                String?                     @db.VarChar(64)\n  relatedDate         String                      @db.VarChar(64)\n  dueDate             DateTime?\n  status              String?                     @db.MediumText\n  isDeleted           Boolean                     @default(false)\n  activityId          String?                     @db.MediumText\n  templateInstanceId  String?                     @db.MediumText\n  creationMethod      String?                     @db.MediumText\n  safetyTaskRuleID    String?                     @db.MediumText\n  safetyTaskHistory   Json?                       @db.Json\n  rank                String?                     @db.MediumText\n  searchable          String?                     @map(\"_searchable\") @db.MediumText\n  resolvedAt          DateTime?                   @map(\"_resolvedAt\")\n  site                String?                     @db.Char(25)\n  siteEntity          Site?                       @relation(fields: [site], references: [id])\n  subcontractor       String?                     @db.Char(25)\n  subcontractorEntity SubcontractorAssignment?    @relation(fields: [subcontractor], references: [id])\n  createdBy           String?                     @db.Char(25)\n  createdByEntity     User?                       @relation(\"SafetyTaskCreatedBy\", fields: [createdBy], references: [id])\n  submittedBy         String?                     @db.Char(25)\n  submittedByEntity   User?                       @relation(\"SafetyTaskSubmittedBy\", fields: [submittedBy], references: [id])\n  participants        SafetyTaskParticipant[]\n  attachments         SafetyTask_attachments[]\n  meetings            SafetyTaskMeeting[]\n  meetingAnalyses     SafetyTaskMeetingAnalysis[]\n\n  @@index([templateInstanceId(length: 191)], map: \"SafetyTask_templateInstanceId\")\n}\n\nmodel SafetyTask_attachments {\n  nodeId     String     @db.Char(25)\n  position   Int\n  value      String     @db.MediumText\n  safetyTask SafetyTask @relation(fields: [nodeId], references: [id])\n\n  @@id([nodeId, position])\n}\n\nmodel SafetyTaskParticipant {\n  // Prisma-side default only: the same 25-character cuid that Prisma 1 generated.\n  id                        String                         @id @default(cuid()) @db.Char(25)\n  createdAt                 DateTime\n  updatedAt                 DateTime\n  safetyTask                String                         @db.Char(25)\n  safetyTaskEntity          SafetyTask                     @relation(fields: [safetyTask], references: [id])\n  employee                  String?                        @db.Char(25)\n  employeeEntity            Employee?                      @relation(fields: [employee], references: [id])\n  user                      String?                        @db.Char(25)\n  userEntity                User?                          @relation(\"SafetyTaskParticipantUser\", fields: [user], references: [id])\n  signedAt                  DateTime?\n  signature                 String?                        @db.Text\n  signatureSource           String?                        @db.VarChar(191)\n  isSignedAuto              Boolean?\n  isWorkerIdentityConfirmed Boolean?\n  workerIdentityConfirmedBy String?                        @db.Char(25)\n  confirmedByEntity         User?                          @relation(\"SafetyTaskParticipantConfirmedByUser\", fields: [workerIdentityConfirmedBy], references: [id])\n  meetingParticipants       SafetyTaskMeetingParticipant[]\n}\n\n// Legacy-owned, read-only. Only what the participants screen shows and searches.\nmodel Employee {\n  id                     String                   @id @db.Char(25)\n  firstName              String\n  lastName               String\n  identificationNumber   String                   @db.MediumText\n  phone                  String?\n  profession             String?\n  employeeImageUrlId     String?                  @db.MediumText\n  professions            Profession[]\n  sites                  SiteWorkActivityStatus[]\n  user                   User[]                   @relation(\"UserEmployee\")\n  safetyTaskParticipants SafetyTaskParticipant[]\n  webPushSubscription    Json?\n}\n\n// Legacy-owned. The worker's link to a site: sticker number on the template signature sheet.\nmodel SiteWorkActivityStatus {\n  id             String   @id @db.Char(25)\n  site           String   @db.Char(25)\n  siteEntity     Site     @relation(fields: [site], references: [id])\n  employee       String   @db.Char(25)\n  employeeEntity Employee @relation(fields: [employee], references: [id])\n  stickerNumber  String?  @db.MediumText\n}\n\n// Legacy-owned, read-only.\nmodel Profession {\n  id             String   @id @db.Char(25)\n  name           String   @db.MediumText\n  employee       String   @db.Char(25)\n  employeeEntity Employee @relation(fields: [employee], references: [id])\n}\n\nmodel SafetyTaskContentSummary {\n  id                    String                   @id @default(cuid()) @db.Char(25)\n  createdAt             DateTime                 @default(now())\n  updatedAt             DateTime                 @updatedAt\n  safetyTask            String                   @db.Char(25)\n  status                String                   @db.VarChar(191)\n  topics                Json?                    @db.Json\n  generatedFromBaseline Boolean                  @default(false)\n  aiConversation        String?                  @unique @db.Char(25)\n  meetings              SafetyTaskMeeting[]      @relation(\"MeetingToContentSummary\")\n  scores                SafetyTaskMeetingScore[]\n}\n\n// Legacy-owned, read-only. Only the recording window is needed: the meeting summary derives its\n// state from whether the recording stopped, and times an interrupted meeting from when it started.\nmodel Recording {\n  id        String    @id @db.Char(25)\n  startedAt DateTime?\n  stoppedAt DateTime?\n}\n\nmodel SafetyTaskMeetingScore {\n  id                   String                         @id @default(cuid()) @db.Char(25)\n  createdAt            DateTime                       @default(now())\n  updatedAt            DateTime                       @updatedAt\n  safetyTask           String                         @db.Char(25)\n  meeting              String?                        @db.Char(25)\n  meetingEntity        SafetyTaskMeeting?             @relation(fields: [meeting], references: [id])\n  contentSummary       String?                        @db.Char(25)\n  contentSummaryEntity SafetyTaskContentSummary?      @relation(fields: [contentSummary], references: [id])\n  status               String                         @db.VarChar(191)\n  scoringPhase         Int?\n  result               Json?                          @db.Json\n  aiConversation       String?                        @unique @db.Char(25)\n  coachResults         SafetyTaskMeetingCoachResult[]\n  analysis             SafetyTaskMeetingAnalysis?     @relation(\"AnalysisMeetingScore\")\n}\n\nmodel SafetyTaskMeetingCoachResult {\n  id                 String                     @id @default(cuid()) @db.Char(25)\n  createdAt          DateTime                   @default(now())\n  updatedAt          DateTime                   @updatedAt\n  safetyTask         String                     @db.Char(25)\n  meetingScore       String                     @db.Char(25)\n  meetingScoreEntity SafetyTaskMeetingScore     @relation(fields: [meetingScore], references: [id])\n  status             String                     @db.VarChar(191)\n  recommendations    Json?                      @db.Json\n  aiConversation     String?                    @unique @db.Char(25)\n  analysis           SafetyTaskMeetingAnalysis? @relation(\"AnalysisMeetingCoach\")\n}\n\nmodel SafetyTaskMeetingAnalysis {\n  id                 String                        @id @default(cuid()) @db.Char(25)\n  createdAt          DateTime                      @default(now())\n  updatedAt          DateTime                      @updatedAt\n  safetyTask         String                        @db.Char(25)\n  safetyTaskEntity   SafetyTask                    @relation(fields: [safetyTask], references: [id])\n  meeting            String                        @db.Char(25)\n  meetingEntity      SafetyTaskMeeting             @relation(fields: [meeting], references: [id])\n  status             String                        @db.VarChar(191)\n  pipelineState      Json?                         @db.Json\n  summary            String?                       @db.MediumText\n  missedTopics       Json?                         @db.Json\n  meetingScore       String?                       @unique @db.Char(25)\n  meetingScoreEntity SafetyTaskMeetingScore?       @relation(\"AnalysisMeetingScore\", fields: [meetingScore], references: [id])\n  meetingCoach       String?                       @unique @db.Char(25)\n  meetingCoachEntity SafetyTaskMeetingCoachResult? @relation(\"AnalysisMeetingCoach\", fields: [meetingCoach], references: [id])\n}\n\nmodel AiJobResult {\n  id             String               @id @default(cuid()) @db.Char(25)\n  createdAt      DateTime             @default(now())\n  updatedAt      DateTime             @updatedAt\n  status         String               @db.VarChar(191)\n  aiConversation String?              @unique @db.Char(25)\n  insights       SafetyTasksInsight[]\n}\n\nmodel SafetyTasksInsight {\n  id                String      @id @default(cuid()) @db.Char(25)\n  createdAt         DateTime    @default(now())\n  updatedAt         DateTime    @updatedAt\n  safetyTask        String      @db.Char(25)\n  aiJobResult       String      @db.Char(25)\n  aiJobResultEntity AiJobResult @relation(fields: [aiJobResult], references: [id])\n  title             String?     @db.VarChar(191)\n  description       String?     @db.VarChar(1000)\n  relatedFieldKey   String?     @db.VarChar(191)\n\n  @@index([safetyTask])\n}\n\nmodel PermitType {\n  id                String                 @id @default(cuid()) @db.Char(25)\n  createdAt         DateTime               @default(now())\n  updatedAt         DateTime               @updatedAt\n  name              String\n  defaultTemplateId String?\n  company           String?                @db.Char(25)\n  preset            String?                @db.Char(25)\n  source            String?\n  rank              String?                @map(\"_rank\")\n  searchable        String?                @map(\"_searchable\")\n  companyEntity     Company?               @relation(fields: [company], references: [id])\n  presetEntity      PermitTypePreset?      @relation(fields: [preset], references: [id])\n  assignments       PermitTypeAssignment[]\n  rules             PermitTypeRule[]\n  permits           Permit[]\n}\n\nmodel PermitTypePreset {\n  id                  String          @id @default(cuid()) @db.Char(25)\n  createdAt           DateTime        @default(now())\n  updatedAt           DateTime        @updatedAt\n  key                 String\n  name                String\n  localization        String?\n  templateId          String?\n  featureConfig       String?         @db.Char(25)\n  isActive            Boolean         @default(true)\n  featureConfigEntity ConfigRevision? @relation(\"PresetFeatureConfig\", fields: [featureConfig], references: [id])\n  permitTypes         PermitType[]\n}\n\nmodel PermitTypeRule {\n  id                  String                   @id @default(cuid()) @db.Char(25)\n  createdAt           DateTime                 @default(now())\n  updatedAt           DateTime                 @updatedAt\n  permitType          String                   @db.Char(25)\n  site                String?                  @db.Char(25)\n  subcontractor       String?                  @db.Char(25)\n  createdBy           String?                  @db.Char(25)\n  isActive            Boolean                  @default(true)\n  templateId          String?\n  featureConfig       String?                  @db.Char(25)\n  permitTypeEntity    PermitType               @relation(fields: [permitType], references: [id])\n  siteEntity          Site?                    @relation(fields: [site], references: [id])\n  subcontractorEntity SubcontractorAssignment? @relation(fields: [subcontractor], references: [id])\n  createdByEntity     User?                    @relation(\"PermitTypeRuleCreatedBy\", fields: [createdBy], references: [id])\n  featureConfigEntity ConfigRevision?          @relation(\"PermitTypeRuleFeatureConfig\", fields: [featureConfig], references: [id])\n  permits             Permit[]\n}\n\nmodel ConfigRevision {\n  id              String           @id @default(cuid()) @db.Char(25)\n  createdAt       DateTime         @default(now())\n  updatedAt       DateTime         @updatedAt\n  createdBy       String?          @db.Char(25)\n  company         String?          @db.Char(25)\n  kind            String\n  data            Json             @db.Json\n  basedOn         String?          @db.Char(25)\n  createdByEntity User?            @relation(\"ConfigRevisionCreatedBy\", fields: [createdBy], references: [id])\n  companyEntity   Company?         @relation(fields: [company], references: [id])\n  basedOnEntity   ConfigRevision?  @relation(\"ConfigRevisionBasedOn\", fields: [basedOn], references: [id])\n  derived         ConfigRevision[] @relation(\"ConfigRevisionBasedOn\")\n\n  presets               PermitTypePreset[]     @relation(\"PresetFeatureConfig\")\n  rules                 PermitTypeRule[]       @relation(\"PermitTypeRuleFeatureConfig\")\n  companyFeatureConfigs CompanyFeatureConfig[]\n}\n\nmodel PermitTypeAssignment {\n  id         String     @id @default(cuid()) @db.Char(25)\n  createdAt  DateTime   @default(now())\n  updatedAt  DateTime   @updatedAt\n  permitType String     @db.Char(25)\n  company    String     @db.Char(25)\n  templateId String?\n  isActive   Boolean    @default(true)\n  typeEntity PermitType @relation(fields: [permitType], references: [id])\n}\n\nmodel Permit {\n  id                 String          @id @default(cuid()) @db.Char(25)\n  createdAt          DateTime        @default(now())\n  updatedAt          DateTime        @updatedAt\n  site               String          @db.Char(25)\n  company            String          @db.Char(25)\n  permitType         String          @db.Char(25)\n  permitTypeEntity   PermitType      @relation(fields: [permitType], references: [id])\n  rule               String?         @db.Char(25)\n  ruleEntity         PermitTypeRule? @relation(fields: [rule], references: [id])\n  serial             Int\n  serialNumber       String\n  status             String?         @db.Char(64)\n  creationMethod     String\n  templateInstanceId String?         @db.Char(25)\n  subcontractor      String          @db.Char(25)\n  startsAt           DateTime?\n  endsAt             DateTime?\n  location           String?\n  permitHolder       String?         @db.Char(25)\n  createdBy          String?         @db.Char(25)\n  approvedBy         String?         @db.Char(25)\n  rank               String?         @map(\"_rank\")\n  searchable         String?         @map(\"_searchable\")\n\n  siteEntity          Site                    @relation(fields: [site], references: [id])\n  subcontractorEntity SubcontractorAssignment @relation(fields: [subcontractor], references: [id])\n  permitHolderEntity  User?                   @relation(\"PermitHolder\", fields: [permitHolder], references: [id])\n  approverEntity      User?                   @relation(\"PermitApprover\", fields: [approvedBy], references: [id])\n  createdByEntity     User?                   @relation(\"PermitCreator\", fields: [createdBy], references: [id])\n\n  @@index([templateInstanceId], map: \"Permit_templateInstanceId\")\n  @@index([updatedAt], map: \"Permit_updatedAt\")\n}\n\nmodel PushToken {\n  id        String   @id @default(cuid()) @db.Char(25)\n  createdAt DateTime @default(now())\n  updatedAt DateTime @updatedAt\n  token     String   @unique\n\n  user       String @db.Char(25)\n  userEntity User   @relation(fields: [user], references: [id])\n}\n\nenum SafetyFormAccessTier {\n  FULL_ONLY\n  ALL\n}\n\nmodel SafetyFormType {\n  id         String                @id @default(cuid()) @db.Char(25)\n  createdAt  DateTime              @default(now())\n  updatedAt  DateTime              @updatedAt\n  name       String\n  company    String?               @db.Char(25)\n  templateId String?\n  accessTier SafetyFormAccessTier?\n  isActive   Boolean               @default(true)\n  archivedAt DateTime?\n\n  forms SafetyForm[]\n}\n\nmodel SafetyForm {\n  id                 String    @id @default(cuid()) @db.Char(25)\n  createdAt          DateTime  @default(now())\n  updatedAt          DateTime  @updatedAt\n  serial             String?\n  formType           String    @db.Char(25)\n  site               String    @db.Char(25)\n  company            String    @db.Char(25)\n  subcontractor      String    @db.Char(25)\n  templateInstanceId String?   @db.Char(25)\n  createdBy          String?   @db.Char(25)\n  creationMethod     String\n  status             String?   @db.Char(25)\n  completedAt        DateTime?\n  completedBy        String?   @db.Char(25)\n  rank               String?   @map(\"_rank\")\n  searchable         String?   @map(\"_searchable\") @db.Text\n  deletedAt          DateTime?\n\n  formTypeEntity      SafetyFormType          @relation(fields: [formType], references: [id])\n  siteEntity          Site                    @relation(fields: [site], references: [id])\n  subcontractorEntity SubcontractorAssignment @relation(fields: [subcontractor], references: [id])\n  createdByEntity     User?                   @relation(\"SafetyFormCreatedBy\", fields: [createdBy], references: [id])\n  completedByEntity   User?                   @relation(\"SafetyFormCompletedBy\", fields: [completedBy], references: [id])\n}\n\nmodel IncidentType {\n  id         String    @id @default(cuid()) @db.Char(25)\n  createdAt  DateTime  @default(now())\n  updatedAt  DateTime  @updatedAt\n  company    String    @db.Char(25)\n  name       String\n  templateId String?\n  isActive   Boolean   @default(true)\n  archivedAt DateTime?\n\n  companyEntity Company        @relation(fields: [company], references: [id])\n  workIncidents WorkIncident[]\n}\n\nmodel WorkIncident {\n  id                 String    @id @default(cuid()) @db.Char(25)\n  createdAt          DateTime  @default(now())\n  updatedAt          DateTime  @updatedAt\n  archivedAt         DateTime?\n  isArchived         Boolean   @default(false)\n  isDeleted          Boolean   @default(false)\n  site               String    @db.Char(25)\n  company            String?   @db.Char(25)\n  subcontractor      String?   @db.Char(25)\n  incidentType       String?   @db.Char(25)\n  serial             Int?\n  serialNumber       String?\n  templateInstanceId String?   @db.Char(25)\n  creationMethod     String?   @db.VarChar(64)\n  workflowVersion    String    @default(\"LEGACY\") @db.VarChar(64)\n  workflowStatus     String?   @db.VarChar(64)\n  date               DateTime\n  status             String?   @db.VarChar(64)\n  reportedBy         String?   @db.Char(25)\n  reportedAt         DateTime?\n\n  siteEntity          Site                     @relation(fields: [site], references: [id])\n  companyEntity       Company?                 @relation(fields: [company], references: [id])\n  subcontractorEntity SubcontractorAssignment? @relation(fields: [subcontractor], references: [id])\n  incidentTypeEntity  IncidentType?            @relation(fields: [incidentType], references: [id])\n  reportedByEntity    User?                    @relation(\"WorkIncidentReportedBy\", fields: [reportedBy], references: [id])\n\n  @@unique([site, serial], map: \"WorkIncident_site_serial_uq\")\n  @@index([site, reportedAt], map: \"WorkIncident_site_reportedAt_idx\")\n  @@index([site, workflowStatus], map: \"WorkIncident_site_workflowStatus_idx\")\n  @@index([incidentType], map: \"WorkIncident_incidentType_idx\")\n}\n\n// Mirrors for branded permit-template context (legacy-owned tables, read-only).\n\nmodel Site {\n  id              String   @id @default(cuid()) @db.Char(25)\n  name            String\n  timezone        String   @db.MediumText\n  ownerCompany    String   @db.Char(25)\n  companyEntity   Company  @relation(fields: [ownerCompany], references: [id])\n  address         String?  @db.Char(25)\n  addressEntity   Address? @relation(fields: [address], references: [id])\n  inactive        Boolean?\n  siteSettings    String?\n  // ISafetyTaskRule[] from shared. Read-only here.\n  safetyTaskRules Json?    @db.Json\n\n  managerAssignments   ManagerAssignment[]\n  permits              Permit[]\n  safetyForms          SafetyForm[]\n  workIncidents        WorkIncident[]\n  safetyTasks          SafetyTask[]\n  subcontractorToSites SubcontractorToSite[]\n  employees            SiteWorkActivityStatus[]\n  permitTypeRules      PermitTypeRule[]\n}\n\nmodel Company {\n  id              String   @id @default(cuid()) @db.Char(25)\n  name            String\n  // Serialized CompanyConfiguration. Read-only here.\n  companySettings String?  @db.MediumText\n  logoUrlId       String?\n  localization    String   @db.MediumText\n  isDemo          Boolean?\n  sites           Site[]\n\n  featureConfigs       CompanyFeatureConfig[]\n  permitTypes          PermitType[]\n  incidentTypes        IncidentType[]\n  workIncidents        WorkIncident[]\n  configRevisions      ConfigRevision[]\n  templateAssignments  TemplateAssignment[]\n  safetyTaskActivities SafetyTaskActivity[]\n  users                User[]\n}\n\nmodel TemplateAssignment {\n  id            String   @id @default(cuid()) @db.Char(25)\n  createdAt     DateTime @default(now())\n  updatedAt     DateTime @updatedAt\n  templateId    String\n  company       String?  @db.Char(25)\n  companyEntity Company? @relation(fields: [company], references: [id])\n  feature       String\n}\n\nmodel Address {\n  id          String  @id @default(cuid()) @db.Char(25)\n  city        String?\n  street      String?\n  houseNumber String?\n  coordinates String?\n  sites       Site[]\n}\n\nmodel SubcontractorAssignment {\n  id          String  @id @default(cuid()) @db.Char(25)\n  name        String  @db.MediumText\n  professions String?\n\n  permits              Permit[]\n  safetyForms          SafetyForm[]\n  workIncidents        WorkIncident[]\n  safetyTasks          SafetyTask[]\n  subcontractorToSites SubcontractorToSite[]\n  permitTypeRules      PermitTypeRule[]\n  users                User[]\n  managerAssignments   ManagerAssignment[]\n}\n\n// Mirrors for the missed-topics planning-quality lookup (legacy-owned tables, read-only).\n// apps/risks owns the write path (contractor risk scoring); apps/risks is planned to merge\n// into apps/safety-tasks, so this data is read directly here instead of via a new HTTP contract.\n\nmodel SubcontractorToSite {\n  id                  String                  @id @default(cuid()) @db.Char(25)\n  createdAt           DateTime                @default(now())\n  lastPresenceDate    String?                 @db.VarChar(10)\n  site                String                  @db.Char(25)\n  siteEntity          Site                    @relation(fields: [site], references: [id])\n  subcontractor       String                  @db.Char(25)\n  subcontractorEntity SubcontractorAssignment @relation(fields: [subcontractor], references: [id])\n}\n\nmodel RiskParameterScore {\n  id              String @id @default(cuid()) @db.Char(25)\n  entityId        String @db.Char(25)\n  entityType      String @db.VarChar(64)\n  parameter       String @db.VarChar(191)\n  relatedDate     String @db.VarChar(10)\n  explanationData Json?  @db.Json\n\n  @@unique([entityType, entityId, relatedDate, parameter], map: \"RiskParameterScore_entity_date_param_uq\")\n}\n\nmodel CompanyFeatureConfig {\n  id        String   @id @default(cuid()) @db.Char(25)\n  companyId String?  @db.Char(25)\n  company   Company? @relation(fields: [companyId], references: [id])\n\n  featureName String @db.VarChar(191)\n  config      Json?  @db.Json\n\n  configRevision       String?         @db.Char(25)\n  configRevisionEntity ConfigRevision? @relation(fields: [configRevision], references: [id])\n\n  @@unique([companyId, featureName])\n}\n\nmodel EntityHistory {\n  id         String   @id @default(cuid()) @db.Char(25)\n  entityId   String   @db.Char(25)\n  entityName String   @db.VarChar(191)\n  action     String   @db.VarChar(191)\n  oldState   String?  @db.VarChar(191)\n  newState   String?  @db.VarChar(191)\n  extraData  Json?    @db.Json\n  userId     String?  @db.Char(25)\n  createdAt  DateTime @default(now())\n  companyId  String?  @db.Char(25)\n\n  @@index([entityId], map: \"EntityHistory_entity_IDX\")\n}\n\nmodel EntityRole {\n  id         String   @id @unique(map: \"id_UNIQUE\") @db.Char(25)\n  // Nullable in the legacy table: the column has no default, so rows written outside Prisma 1 can\n  // hold NULL. Declaring it non-null would make Prisma throw when it reads one.\n  isDeleted  Boolean? @default(value: false)\n  entityId   String?\n  entityType String\n  roleName   String\n  userId     String\n  user       User     @relation(fields: [userId], references: [id])\n}\n\nmodel EntityLink {\n  id        String    @id @default(cuid()) @db.Char(25)\n  createdAt DateTime  @default(now())\n  createdBy String    @db.Char(25)\n  deletedAt DateTime?\n  deletedBy String?   @db.Char(25)\n\n  entityAType String @db.VarChar(64)\n  entityAId   String @db.Char(25)\n  entityBType String @db.VarChar(64)\n  entityBId   String @db.Char(25)\n\n  @@unique([entityAType, entityAId, entityBType, entityBId], map: \"EntityLink_pair_uq\")\n  @@index([entityBType, entityBId], map: \"EntityLink_entityB_IDX\")\n}\n\nmodel ManagerAssignment {\n  id            String @id @unique(map: \"id_UNIQUE\") @db.Char(25)\n  manager       String\n  site          String\n  managerEntity User   @relation(fields: [manager], references: [id])\n  siteEntity    Site   @relation(fields: [site], references: [id])\n\n  // NULL means the assignment covers the whole company instead of one subcontractor.\n  subcontractor       String?                  @db.Char(25)\n  subcontractorEntity SubcontractorAssignment? @relation(fields: [subcontractor], references: [id])\n\n  active   Boolean?\n  jobTitle String?\n}\n",
-  "inlineSchemaHash": "6b6f5f4c302bc489c2aff8237d2150d6810add604780e5ec577a7dd518d667d7",
+  "inlineSchema": "datasource db {\n  provider = \"mysql\"\n  url      = env(\"DATABASE_URL\")\n}\n\ngenerator client {\n  provider     = \"prisma-client\"\n  engineType   = \"client\"\n  runtime      = \"nodejs\"\n  moduleFormat = \"cjs\"\n  output       = \"./generated\"\n}\n\nenum Role {\n  ADMIN\n  COMPANY_MANAGER\n  PROJECT_MANAGER\n  SITE_MANAGER\n  BACKOFFICE\n  SUBCONTRACTOR\n  INSPECTOR\n  NONE\n}\n\nmodel SafetyTaskMeeting {\n  id                   String                         @id @default(cuid()) @db.Char(25)\n  createdAt            DateTime                       @default(now())\n  updatedAt            DateTime                       @updatedAt\n  safetyTask           String                         @db.Char(25)\n  safetyTaskEntity     SafetyTask                     @relation(fields: [safetyTask], references: [id])\n  contentSummary       String?                        @db.Char(25)\n  contentSummaryEntity SafetyTaskContentSummary?      @relation(\"MeetingToContentSummary\", fields: [contentSummary], references: [id])\n  recordingId          String?                        @unique @db.VarChar(191)\n  status               String                         @db.VarChar(191)\n  // The user who recorded the meeting, captured from the authenticated request at meeting creation.\n  recordedBy           String?                        @db.Char(25)\n  durationMs           Int?\n  // Set only on the task's current meeting (latest non-cancelled); null on the others.\n  meetingState         String?                        @db.MediumText\n  participants         SafetyTaskMeetingParticipant[]\n  scores               SafetyTaskMeetingScore[]\n  analyses             SafetyTaskMeetingAnalysis[]\n}\n\n// Sparse extension table — one row per participant only when meeting-specific data exists.\n// Base participant list comes from SafetyTaskParticipant on the safety task.\n// Rows are created by the analysis pipeline, not at meeting start.\nmodel SafetyTaskMeetingParticipant {\n  id                    String                @id @default(cuid()) @db.Char(25)\n  createdAt             DateTime              @default(now())\n  meeting               String                @db.Char(25)\n  meetingEntity         SafetyTaskMeeting     @relation(fields: [meeting], references: [id])\n  safetyTaskParticipant String                @db.Char(25)\n  participantEntity     SafetyTaskParticipant @relation(fields: [safetyTaskParticipant], references: [id])\n\n  @@unique([meeting, safetyTaskParticipant])\n}\n\nmodel SafetyTaskActivity {\n  id                     String                       @id @default(cuid()) @db.Char(25)\n  createdAt              DateTime                     @default(now())\n  updatedAt              DateTime                     @updatedAt\n  name                   String                       @db.MediumText\n  isActive               Boolean                      @default(true)\n  isDeleted              Boolean                      @default(false)\n  relatedSafetyTaskTypes Json                         @db.Json\n  company                String                       @db.Char(25)\n  companyEntity          Company                      @relation(fields: [company], references: [id])\n  searchable             String                       @map(\"_searchable\") @db.Text\n  activityTemplates      SafetyTaskActivityTemplate[]\n}\n\n// M:N link between activities and templates. templateId is owned by the templates service\n// Product rule: at most one active template per activity (enforced in write scripts/services).\nmodel SafetyTaskActivityTemplate {\n  id             String             @id @default(cuid()) @db.Char(25)\n  activityId     String             @db.Char(25)\n  activityEntity SafetyTaskActivity @relation(fields: [activityId], references: [id])\n  templateId     String             @db.Char(25)\n\n  @@index([activityId])\n  @@index([templateId])\n}\n\n// ── Legacy read-only mirrors ──────────────────────────────────────────────────\n// All models below are owned by the legacy server (server/prisma).\n// Migrations are managed by Prisma 1 — do not add these models to any migration here.\n\nmodel User {\n  id                String  @id @unique(map: \"id_UNIQUE\") @db.Char(25)\n  firstName         String?\n  lastName          String?\n  profileImageUrlId String?\n  jobTitle          String?\n  phone             String?\n  email             String?\n\n  subcontractor       String?                  @db.Char(25)\n  subcontractorEntity SubcontractorAssignment? @relation(fields: [subcontractor], references: [id])\n\n  pushTokens         PushToken[]\n  managerAssignments ManagerAssignment[]\n  entityRoles        EntityRole[]\n  role               Role?               @default(NONE)\n  isActive           Boolean?            @default(true)\n\n  isSystem Boolean @default(false)\n\n  company       String?  @db.Char(25)\n  companyEntity Company? @relation(fields: [company], references: [id])\n\n  heldPermits            Permit[]                @relation(\"PermitHolder\")\n  approvedPermits        Permit[]                @relation(\"PermitApprover\")\n  createdPermits         Permit[]                @relation(\"PermitCreator\")\n  createdSafetyForms     SafetyForm[]            @relation(\"SafetyFormCreatedBy\")\n  completedSafetyForms   SafetyForm[]            @relation(\"SafetyFormCompletedBy\")\n  reportedWorkIncidents  WorkIncident[]          @relation(\"WorkIncidentReportedBy\")\n  createdSafetyTasks     SafetyTask[]            @relation(\"SafetyTaskCreatedBy\")\n  submittedSafetyTasks   SafetyTask[]            @relation(\"SafetyTaskSubmittedBy\")\n  employee               String?                 @db.Char(25)\n  employeeEntity         Employee?               @relation(\"UserEmployee\", fields: [employee], references: [id])\n  confirmedParticipants  SafetyTaskParticipant[] @relation(\"SafetyTaskParticipantConfirmedByUser\")\n  safetyTaskParticipants SafetyTaskParticipant[] @relation(\"SafetyTaskParticipantUser\")\n  createdPermitTypeRules PermitTypeRule[]        @relation(\"PermitTypeRuleCreatedBy\")\n  createdConfigRevisions ConfigRevision[]        @relation(\"ConfigRevisionCreatedBy\")\n}\n\nmodel SafetyTask {\n  id                  String                      @id @db.Char(25)\n  createdAt           DateTime\n  updatedAt           DateTime\n  lastSubmittedAt     DateTime?\n  type                String?                     @db.VarChar(64)\n  relatedDate         String                      @db.VarChar(64)\n  dueDate             DateTime?\n  status              String?                     @db.MediumText\n  isDeleted           Boolean                     @default(false)\n  activityId          String?                     @db.MediumText\n  templateInstanceId  String?                     @db.MediumText\n  creationMethod      String?                     @db.MediumText\n  safetyTaskRuleID    String?                     @db.MediumText\n  safetyTaskHistory   Json?                       @db.Json\n  rank                String?                     @db.MediumText\n  searchable          String?                     @map(\"_searchable\") @db.MediumText\n  resolvedAt          DateTime?                   @map(\"_resolvedAt\")\n  site                String?                     @db.Char(25)\n  siteEntity          Site?                       @relation(fields: [site], references: [id])\n  subcontractor       String?                     @db.Char(25)\n  subcontractorEntity SubcontractorAssignment?    @relation(fields: [subcontractor], references: [id])\n  createdBy           String?                     @db.Char(25)\n  createdByEntity     User?                       @relation(\"SafetyTaskCreatedBy\", fields: [createdBy], references: [id])\n  submittedBy         String?                     @db.Char(25)\n  submittedByEntity   User?                       @relation(\"SafetyTaskSubmittedBy\", fields: [submittedBy], references: [id])\n  participants        SafetyTaskParticipant[]\n  attachments         SafetyTask_attachments[]\n  meetings            SafetyTaskMeeting[]\n  meetingAnalyses     SafetyTaskMeetingAnalysis[]\n\n  @@index([templateInstanceId(length: 191)], map: \"SafetyTask_templateInstanceId\")\n}\n\nmodel SafetyTask_attachments {\n  nodeId     String     @db.Char(25)\n  position   Int\n  value      String     @db.MediumText\n  safetyTask SafetyTask @relation(fields: [nodeId], references: [id])\n\n  @@id([nodeId, position])\n}\n\nmodel SafetyTaskParticipant {\n  // Prisma-side default only: the same 25-character cuid that Prisma 1 generated.\n  id                        String                         @id @default(cuid()) @db.Char(25)\n  createdAt                 DateTime\n  updatedAt                 DateTime\n  safetyTask                String                         @db.Char(25)\n  safetyTaskEntity          SafetyTask                     @relation(fields: [safetyTask], references: [id])\n  employee                  String?                        @db.Char(25)\n  employeeEntity            Employee?                      @relation(fields: [employee], references: [id])\n  user                      String?                        @db.Char(25)\n  userEntity                User?                          @relation(\"SafetyTaskParticipantUser\", fields: [user], references: [id])\n  signedAt                  DateTime?\n  signature                 String?                        @db.Text\n  signatureSource           String?                        @db.VarChar(191)\n  isSignedAuto              Boolean?\n  isWorkerIdentityConfirmed Boolean?\n  workerIdentityConfirmedBy String?                        @db.Char(25)\n  confirmedByEntity         User?                          @relation(\"SafetyTaskParticipantConfirmedByUser\", fields: [workerIdentityConfirmedBy], references: [id])\n  meetingParticipants       SafetyTaskMeetingParticipant[]\n}\n\n// Legacy-owned, read-only. Only what the participants screen shows and searches.\nmodel Employee {\n  id                     String                   @id @db.Char(25)\n  firstName              String\n  lastName               String\n  identificationNumber   String                   @db.MediumText\n  phone                  String?\n  profession             String?\n  employeeImageUrlId     String?                  @db.MediumText\n  professions            Profession[]\n  sites                  SiteWorkActivityStatus[]\n  user                   User[]                   @relation(\"UserEmployee\")\n  safetyTaskParticipants SafetyTaskParticipant[]\n  webPushSubscription    Json?\n}\n\n// Legacy-owned. The worker's link to a site: sticker number on the template signature sheet.\nmodel SiteWorkActivityStatus {\n  id                 String             @id @db.Char(25)\n  site               String             @db.Char(25)\n  siteEntity         Site               @relation(fields: [site], references: [id])\n  employee           String             @db.Char(25)\n  employeeEntity     Employee           @relation(fields: [employee], references: [id])\n  stickerNumber      String?            @db.MediumText\n  // Read-only here\n  subcontractorId    String             @db.Char(25)\n  C_presentOnSite    Boolean?\n  attendanceStatuses AttendanceStatus[]\n  attendancesDaily   AttendanceDaily[]\n}\n\n// Read-only here\nmodel AttendanceDaily {\n  id                           String                 @id @unique(map: \"id_UNIQUE\") @db.Char(25)\n  site                         String\n  siteEntity                   Site                   @relation(fields: [site], references: [id])\n  siteWorkActivityStatus       String\n  siteWorkActivityStatusEntity SiteWorkActivityStatus @relation(fields: [siteWorkActivityStatus], references: [id])\n  day                          String\n  firstStartTime               String?\n}\n\n// Read-only here\nmodel AttendanceStatus {\n  id                           String                 @id @unique(map: \"id_UNIQUE\") @db.Char(25)\n  reportDate                   DateTime\n  siteWorkActivityStatus       String\n  siteWorkActivityStatusEntity SiteWorkActivityStatus @relation(fields: [siteWorkActivityStatus], references: [id])\n  status                       String\n  reportedBySystemReason       String?\n}\n\n// Legacy-owned, read-only.\nmodel Profession {\n  id             String   @id @db.Char(25)\n  name           String   @db.MediumText\n  employee       String   @db.Char(25)\n  employeeEntity Employee @relation(fields: [employee], references: [id])\n}\n\nmodel SafetyTaskContentSummary {\n  id                    String                   @id @default(cuid()) @db.Char(25)\n  createdAt             DateTime                 @default(now())\n  updatedAt             DateTime                 @updatedAt\n  safetyTask            String                   @db.Char(25)\n  status                String                   @db.VarChar(191)\n  topics                Json?                    @db.Json\n  generatedFromBaseline Boolean                  @default(false)\n  aiConversation        String?                  @unique @db.Char(25)\n  meetings              SafetyTaskMeeting[]      @relation(\"MeetingToContentSummary\")\n  scores                SafetyTaskMeetingScore[]\n}\n\n// Legacy-owned, read-only. Only the recording window is needed: the meeting summary derives its\n// state from whether the recording stopped, and times an interrupted meeting from when it started.\nmodel Recording {\n  id        String    @id @db.Char(25)\n  startedAt DateTime?\n  stoppedAt DateTime?\n}\n\nmodel SafetyTaskMeetingScore {\n  id                   String                         @id @default(cuid()) @db.Char(25)\n  createdAt            DateTime                       @default(now())\n  updatedAt            DateTime                       @updatedAt\n  safetyTask           String                         @db.Char(25)\n  meeting              String?                        @db.Char(25)\n  meetingEntity        SafetyTaskMeeting?             @relation(fields: [meeting], references: [id])\n  contentSummary       String?                        @db.Char(25)\n  contentSummaryEntity SafetyTaskContentSummary?      @relation(fields: [contentSummary], references: [id])\n  status               String                         @db.VarChar(191)\n  scoringPhase         Int?\n  result               Json?                          @db.Json\n  aiConversation       String?                        @unique @db.Char(25)\n  coachResults         SafetyTaskMeetingCoachResult[]\n  analysis             SafetyTaskMeetingAnalysis?     @relation(\"AnalysisMeetingScore\")\n}\n\nmodel SafetyTaskMeetingCoachResult {\n  id                 String                     @id @default(cuid()) @db.Char(25)\n  createdAt          DateTime                   @default(now())\n  updatedAt          DateTime                   @updatedAt\n  safetyTask         String                     @db.Char(25)\n  meetingScore       String                     @db.Char(25)\n  meetingScoreEntity SafetyTaskMeetingScore     @relation(fields: [meetingScore], references: [id])\n  status             String                     @db.VarChar(191)\n  recommendations    Json?                      @db.Json\n  aiConversation     String?                    @unique @db.Char(25)\n  analysis           SafetyTaskMeetingAnalysis? @relation(\"AnalysisMeetingCoach\")\n}\n\nmodel SafetyTaskMeetingAnalysis {\n  id                 String                        @id @default(cuid()) @db.Char(25)\n  createdAt          DateTime                      @default(now())\n  updatedAt          DateTime                      @updatedAt\n  safetyTask         String                        @db.Char(25)\n  safetyTaskEntity   SafetyTask                    @relation(fields: [safetyTask], references: [id])\n  meeting            String                        @db.Char(25)\n  meetingEntity      SafetyTaskMeeting             @relation(fields: [meeting], references: [id])\n  status             String                        @db.VarChar(191)\n  pipelineState      Json?                         @db.Json\n  summary            String?                       @db.MediumText\n  missedTopics       Json?                         @db.Json\n  meetingScore       String?                       @unique @db.Char(25)\n  meetingScoreEntity SafetyTaskMeetingScore?       @relation(\"AnalysisMeetingScore\", fields: [meetingScore], references: [id])\n  meetingCoach       String?                       @unique @db.Char(25)\n  meetingCoachEntity SafetyTaskMeetingCoachResult? @relation(\"AnalysisMeetingCoach\", fields: [meetingCoach], references: [id])\n}\n\nmodel AiJobResult {\n  id             String               @id @default(cuid()) @db.Char(25)\n  createdAt      DateTime             @default(now())\n  updatedAt      DateTime             @updatedAt\n  status         String               @db.VarChar(191)\n  aiConversation String?              @unique @db.Char(25)\n  insights       SafetyTasksInsight[]\n}\n\nmodel SafetyTasksInsight {\n  id                String      @id @default(cuid()) @db.Char(25)\n  createdAt         DateTime    @default(now())\n  updatedAt         DateTime    @updatedAt\n  safetyTask        String      @db.Char(25)\n  aiJobResult       String      @db.Char(25)\n  aiJobResultEntity AiJobResult @relation(fields: [aiJobResult], references: [id])\n  title             String?     @db.VarChar(191)\n  description       String?     @db.VarChar(1000)\n  relatedFieldKey   String?     @db.VarChar(191)\n\n  @@index([safetyTask])\n}\n\nmodel PermitType {\n  id            String            @id @default(cuid()) @db.Char(25)\n  createdAt     DateTime          @default(now())\n  updatedAt     DateTime          @updatedAt\n  name          String\n  company       String            @db.Char(25)\n  preset        String?           @db.Char(25)\n  source        String\n  rank          String?           @map(\"_rank\")\n  searchable    String?           @map(\"_searchable\")\n  companyEntity Company           @relation(fields: [company], references: [id])\n  presetEntity  PermitTypePreset? @relation(fields: [preset], references: [id])\n  rules         PermitTypeRule[]\n  permits       Permit[]\n}\n\nmodel PermitTypePreset {\n  id                  String          @id @default(cuid()) @db.Char(25)\n  createdAt           DateTime        @default(now())\n  updatedAt           DateTime        @updatedAt\n  key                 String\n  name                String\n  localization        String?\n  templateId          String?\n  featureConfig       String?         @db.Char(25)\n  isActive            Boolean         @default(true)\n  featureConfigEntity ConfigRevision? @relation(\"PresetFeatureConfig\", fields: [featureConfig], references: [id])\n  permitTypes         PermitType[]\n}\n\nmodel PermitTypeRule {\n  id                  String                   @id @default(cuid()) @db.Char(25)\n  createdAt           DateTime                 @default(now())\n  updatedAt           DateTime                 @updatedAt\n  permitType          String                   @db.Char(25)\n  site                String?                  @db.Char(25)\n  subcontractor       String?                  @db.Char(25)\n  createdBy           String?                  @db.Char(25)\n  isActive            Boolean                  @default(true)\n  templateId          String?\n  featureConfig       String?                  @db.Char(25)\n  permitTypeEntity    PermitType               @relation(fields: [permitType], references: [id])\n  siteEntity          Site?                    @relation(fields: [site], references: [id])\n  subcontractorEntity SubcontractorAssignment? @relation(fields: [subcontractor], references: [id])\n  createdByEntity     User?                    @relation(\"PermitTypeRuleCreatedBy\", fields: [createdBy], references: [id])\n  featureConfigEntity ConfigRevision?          @relation(\"PermitTypeRuleFeatureConfig\", fields: [featureConfig], references: [id])\n  permits             Permit[]\n}\n\nmodel ConfigRevision {\n  id              String           @id @default(cuid()) @db.Char(25)\n  createdAt       DateTime         @default(now())\n  updatedAt       DateTime         @updatedAt\n  createdBy       String?          @db.Char(25)\n  company         String?          @db.Char(25)\n  kind            String\n  data            Json             @db.Json\n  basedOn         String?          @db.Char(25)\n  createdByEntity User?            @relation(\"ConfigRevisionCreatedBy\", fields: [createdBy], references: [id])\n  companyEntity   Company?         @relation(fields: [company], references: [id])\n  basedOnEntity   ConfigRevision?  @relation(\"ConfigRevisionBasedOn\", fields: [basedOn], references: [id])\n  derived         ConfigRevision[] @relation(\"ConfigRevisionBasedOn\")\n\n  presets               PermitTypePreset[]     @relation(\"PresetFeatureConfig\")\n  rules                 PermitTypeRule[]       @relation(\"PermitTypeRuleFeatureConfig\")\n  companyFeatureConfigs CompanyFeatureConfig[]\n}\n\nmodel Permit {\n  id                 String         @id @default(cuid()) @db.Char(25)\n  createdAt          DateTime       @default(now())\n  updatedAt          DateTime       @updatedAt\n  site               String         @db.Char(25)\n  company            String         @db.Char(25)\n  permitType         String         @db.Char(25)\n  permitTypeEntity   PermitType     @relation(fields: [permitType], references: [id])\n  rule               String         @db.Char(25)\n  ruleEntity         PermitTypeRule @relation(fields: [rule], references: [id])\n  serial             Int\n  serialNumber       String\n  status             String?        @db.Char(64)\n  creationMethod     String\n  templateInstanceId String?        @db.Char(25)\n  subcontractor      String         @db.Char(25)\n  startsAt           DateTime?\n  endsAt             DateTime?\n  location           String?\n  permitHolder       String?        @db.Char(25)\n  createdBy          String?        @db.Char(25)\n  approvedBy         String?        @db.Char(25)\n  rank               String?        @map(\"_rank\")\n  searchable         String?        @map(\"_searchable\")\n\n  siteEntity          Site                    @relation(fields: [site], references: [id])\n  subcontractorEntity SubcontractorAssignment @relation(fields: [subcontractor], references: [id])\n  permitHolderEntity  User?                   @relation(\"PermitHolder\", fields: [permitHolder], references: [id])\n  approverEntity      User?                   @relation(\"PermitApprover\", fields: [approvedBy], references: [id])\n  createdByEntity     User?                   @relation(\"PermitCreator\", fields: [createdBy], references: [id])\n\n  @@index([templateInstanceId], map: \"Permit_templateInstanceId\")\n  @@index([updatedAt], map: \"Permit_updatedAt\")\n}\n\nmodel PushToken {\n  id        String   @id @default(cuid()) @db.Char(25)\n  createdAt DateTime @default(now())\n  updatedAt DateTime @updatedAt\n  token     String   @unique\n\n  user       String @db.Char(25)\n  userEntity User   @relation(fields: [user], references: [id])\n}\n\nenum SafetyFormAccessTier {\n  FULL_ONLY\n  ALL\n}\n\nmodel SafetyFormType {\n  id         String                @id @default(cuid()) @db.Char(25)\n  createdAt  DateTime              @default(now())\n  updatedAt  DateTime              @updatedAt\n  name       String\n  company    String?               @db.Char(25)\n  templateId String?\n  accessTier SafetyFormAccessTier?\n  isActive   Boolean               @default(true)\n  archivedAt DateTime?\n\n  forms SafetyForm[]\n}\n\nmodel SafetyForm {\n  id                 String    @id @default(cuid()) @db.Char(25)\n  createdAt          DateTime  @default(now())\n  updatedAt          DateTime  @updatedAt\n  serial             String?\n  formType           String    @db.Char(25)\n  site               String    @db.Char(25)\n  company            String    @db.Char(25)\n  subcontractor      String    @db.Char(25)\n  templateInstanceId String?   @db.Char(25)\n  createdBy          String?   @db.Char(25)\n  creationMethod     String\n  status             String?   @db.Char(25)\n  completedAt        DateTime?\n  completedBy        String?   @db.Char(25)\n  rank               String?   @map(\"_rank\")\n  searchable         String?   @map(\"_searchable\") @db.Text\n  deletedAt          DateTime?\n\n  formTypeEntity      SafetyFormType          @relation(fields: [formType], references: [id])\n  siteEntity          Site                    @relation(fields: [site], references: [id])\n  subcontractorEntity SubcontractorAssignment @relation(fields: [subcontractor], references: [id])\n  createdByEntity     User?                   @relation(\"SafetyFormCreatedBy\", fields: [createdBy], references: [id])\n  completedByEntity   User?                   @relation(\"SafetyFormCompletedBy\", fields: [completedBy], references: [id])\n}\n\nmodel IncidentType {\n  id         String    @id @default(cuid()) @db.Char(25)\n  createdAt  DateTime  @default(now())\n  updatedAt  DateTime  @updatedAt\n  company    String    @db.Char(25)\n  name       String\n  templateId String?\n  isActive   Boolean   @default(true)\n  archivedAt DateTime?\n\n  companyEntity Company        @relation(fields: [company], references: [id])\n  workIncidents WorkIncident[]\n}\n\nmodel WorkIncident {\n  id                 String    @id @default(cuid()) @db.Char(25)\n  createdAt          DateTime  @default(now())\n  updatedAt          DateTime  @updatedAt\n  archivedAt         DateTime?\n  isArchived         Boolean   @default(false)\n  isDeleted          Boolean   @default(false)\n  site               String    @db.Char(25)\n  company            String?   @db.Char(25)\n  subcontractor      String?   @db.Char(25)\n  incidentType       String?   @db.Char(25)\n  serial             Int?\n  serialNumber       String?\n  templateInstanceId String?   @db.Char(25)\n  creationMethod     String?   @db.VarChar(64)\n  workflowVersion    String    @default(\"LEGACY\") @db.VarChar(64)\n  workflowStatus     String?   @db.VarChar(64)\n  date               DateTime\n  status             String?   @db.VarChar(64)\n  reportedBy         String?   @db.Char(25)\n  reportedAt         DateTime?\n\n  siteEntity          Site                     @relation(fields: [site], references: [id])\n  companyEntity       Company?                 @relation(fields: [company], references: [id])\n  subcontractorEntity SubcontractorAssignment? @relation(fields: [subcontractor], references: [id])\n  incidentTypeEntity  IncidentType?            @relation(fields: [incidentType], references: [id])\n  reportedByEntity    User?                    @relation(\"WorkIncidentReportedBy\", fields: [reportedBy], references: [id])\n\n  @@unique([site, serial], map: \"WorkIncident_site_serial_uq\")\n  @@index([site, reportedAt], map: \"WorkIncident_site_reportedAt_idx\")\n  @@index([site, workflowStatus], map: \"WorkIncident_site_workflowStatus_idx\")\n  @@index([incidentType], map: \"WorkIncident_incidentType_idx\")\n}\n\n// Mirrors for branded permit-template context (legacy-owned tables, read-only).\n\nmodel Site {\n  id              String   @id @default(cuid()) @db.Char(25)\n  name            String\n  timezone        String   @db.MediumText\n  ownerCompany    String   @db.Char(25)\n  companyEntity   Company  @relation(fields: [ownerCompany], references: [id])\n  address         String?  @db.Char(25)\n  addressEntity   Address? @relation(fields: [address], references: [id])\n  inactive        Boolean?\n  siteSettings    String?\n  // ISafetyTaskRule[] from shared. Read-only here.\n  safetyTaskRules Json?    @db.Json\n  autoAttendance  Boolean?\n\n  managerAssignments   ManagerAssignment[]\n  permits              Permit[]\n  safetyForms          SafetyForm[]\n  workIncidents        WorkIncident[]\n  safetyTasks          SafetyTask[]\n  subcontractorToSites SubcontractorToSite[]\n  employees            SiteWorkActivityStatus[]\n  permitTypeRules      PermitTypeRule[]\n  attendancesDaily     AttendanceDaily[]\n}\n\nmodel Company {\n  id              String   @id @default(cuid()) @db.Char(25)\n  name            String\n  // Serialized CompanyConfiguration. Read-only here.\n  companySettings String?  @db.MediumText\n  logoUrlId       String?\n  localization    String   @db.MediumText\n  isDemo          Boolean?\n  sites           Site[]\n\n  featureConfigs       CompanyFeatureConfig[]\n  permitTypes          PermitType[]\n  incidentTypes        IncidentType[]\n  workIncidents        WorkIncident[]\n  configRevisions      ConfigRevision[]\n  templateAssignments  TemplateAssignment[]\n  safetyTaskActivities SafetyTaskActivity[]\n  users                User[]\n}\n\nmodel TemplateAssignment {\n  id            String   @id @default(cuid()) @db.Char(25)\n  createdAt     DateTime @default(now())\n  updatedAt     DateTime @updatedAt\n  templateId    String\n  company       String?  @db.Char(25)\n  companyEntity Company? @relation(fields: [company], references: [id])\n  feature       String\n}\n\nmodel Address {\n  id          String  @id @default(cuid()) @db.Char(25)\n  city        String?\n  street      String?\n  houseNumber String?\n  coordinates String?\n  sites       Site[]\n}\n\nmodel SubcontractorAssignment {\n  id          String  @id @default(cuid()) @db.Char(25)\n  name        String  @db.MediumText\n  professions String?\n\n  permits              Permit[]\n  safetyForms          SafetyForm[]\n  workIncidents        WorkIncident[]\n  safetyTasks          SafetyTask[]\n  subcontractorToSites SubcontractorToSite[]\n  permitTypeRules      PermitTypeRule[]\n  users                User[]\n  managerAssignments   ManagerAssignment[]\n}\n\n// Mirrors for the missed-topics planning-quality lookup (legacy-owned tables, read-only).\n// apps/risks owns the write path (contractor risk scoring); apps/risks is planned to merge\n// into apps/safety-tasks, so this data is read directly here instead of via a new HTTP contract.\n\nmodel SubcontractorToSite {\n  id                  String                  @id @default(cuid()) @db.Char(25)\n  createdAt           DateTime                @default(now())\n  lastPresenceDate    String?                 @db.VarChar(10)\n  site                String                  @db.Char(25)\n  siteEntity          Site                    @relation(fields: [site], references: [id])\n  subcontractor       String                  @db.Char(25)\n  subcontractorEntity SubcontractorAssignment @relation(fields: [subcontractor], references: [id])\n}\n\nmodel RiskParameterScore {\n  id              String @id @default(cuid()) @db.Char(25)\n  entityId        String @db.Char(25)\n  entityType      String @db.VarChar(64)\n  parameter       String @db.VarChar(191)\n  relatedDate     String @db.VarChar(10)\n  explanationData Json?  @db.Json\n\n  @@unique([entityType, entityId, relatedDate, parameter], map: \"RiskParameterScore_entity_date_param_uq\")\n}\n\nmodel CompanyFeatureConfig {\n  id        String   @id @default(cuid()) @db.Char(25)\n  companyId String?  @db.Char(25)\n  company   Company? @relation(fields: [companyId], references: [id])\n\n  featureName String @db.VarChar(191)\n\n  configRevision       String         @db.Char(25)\n  configRevisionEntity ConfigRevision @relation(fields: [configRevision], references: [id])\n\n  @@unique([companyId, featureName])\n}\n\nmodel EntityHistory {\n  id         String   @id @default(cuid()) @db.Char(25)\n  entityId   String   @db.Char(25)\n  entityName String   @db.VarChar(191)\n  action     String   @db.VarChar(191)\n  oldState   String?  @db.VarChar(191)\n  newState   String?  @db.VarChar(191)\n  extraData  Json?    @db.Json\n  userId     String?  @db.Char(25)\n  createdAt  DateTime @default(now())\n  companyId  String?  @db.Char(25)\n\n  @@index([entityId], map: \"EntityHistory_entity_IDX\")\n}\n\nmodel EntityRole {\n  id         String   @id @unique(map: \"id_UNIQUE\") @db.Char(25)\n  // Nullable in the legacy table: the column has no default, so rows written outside Prisma 1 can\n  // hold NULL. Declaring it non-null would make Prisma throw when it reads one.\n  isDeleted  Boolean? @default(value: false)\n  entityId   String?\n  entityType String\n  roleName   String\n  userId     String\n  user       User     @relation(fields: [userId], references: [id])\n}\n\nmodel EntityLink {\n  id        String    @id @default(cuid()) @db.Char(25)\n  createdAt DateTime  @default(now())\n  createdBy String    @db.Char(25)\n  deletedAt DateTime?\n  deletedBy String?   @db.Char(25)\n\n  entityAType String @db.VarChar(64)\n  entityAId   String @db.Char(25)\n  entityBType String @db.VarChar(64)\n  entityBId   String @db.Char(25)\n\n  @@unique([entityAType, entityAId, entityBType, entityBId], map: \"EntityLink_pair_uq\")\n  @@index([entityBType, entityBId], map: \"EntityLink_entityB_IDX\")\n}\n\nmodel ManagerAssignment {\n  id            String @id @unique(map: \"id_UNIQUE\") @db.Char(25)\n  manager       String\n  site          String\n  managerEntity User   @relation(fields: [manager], references: [id])\n  siteEntity    Site   @relation(fields: [site], references: [id])\n\n  // NULL means the assignment covers the whole company instead of one subcontractor.\n  subcontractor       String?                  @db.Char(25)\n  subcontractorEntity SubcontractorAssignment? @relation(fields: [subcontractor], references: [id])\n\n  active   Boolean?\n  jobTitle String?\n}\n",
+  "inlineSchemaHash": "7160b0abd28b92aae40dc32fea8a907b9da543753f6f622cd55dcacb0336606c",
   "copyEngine": true,
   "runtimeDataModel": {
     "models": {},
@@ -63,7 +63,7 @@ const config: runtime.GetPrismaClientConfig = {
   "dirname": ""
 }
 
-config.runtimeDataModel = JSON.parse("{\"models\":{\"SafetyTaskMeeting\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"safetyTask\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"safetyTaskEntity\",\"kind\":\"object\",\"type\":\"SafetyTask\",\"relationName\":\"SafetyTaskToSafetyTaskMeeting\"},{\"name\":\"contentSummary\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"contentSummaryEntity\",\"kind\":\"object\",\"type\":\"SafetyTaskContentSummary\",\"relationName\":\"MeetingToContentSummary\"},{\"name\":\"recordingId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"status\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"recordedBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"durationMs\",\"kind\":\"scalar\",\"type\":\"Int\"},{\"name\":\"meetingState\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"participants\",\"kind\":\"object\",\"type\":\"SafetyTaskMeetingParticipant\",\"relationName\":\"SafetyTaskMeetingToSafetyTaskMeetingParticipant\"},{\"name\":\"scores\",\"kind\":\"object\",\"type\":\"SafetyTaskMeetingScore\",\"relationName\":\"SafetyTaskMeetingToSafetyTaskMeetingScore\"},{\"name\":\"analyses\",\"kind\":\"object\",\"type\":\"SafetyTaskMeetingAnalysis\",\"relationName\":\"SafetyTaskMeetingToSafetyTaskMeetingAnalysis\"}],\"dbName\":null},\"SafetyTaskMeetingParticipant\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"meeting\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"meetingEntity\",\"kind\":\"object\",\"type\":\"SafetyTaskMeeting\",\"relationName\":\"SafetyTaskMeetingToSafetyTaskMeetingParticipant\"},{\"name\":\"safetyTaskParticipant\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"participantEntity\",\"kind\":\"object\",\"type\":\"SafetyTaskParticipant\",\"relationName\":\"SafetyTaskMeetingParticipantToSafetyTaskParticipant\"}],\"dbName\":null},\"SafetyTaskActivity\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"name\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"isActive\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"isDeleted\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"relatedSafetyTaskTypes\",\"kind\":\"scalar\",\"type\":\"Json\"},{\"name\":\"company\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"companyEntity\",\"kind\":\"object\",\"type\":\"Company\",\"relationName\":\"CompanyToSafetyTaskActivity\"},{\"name\":\"searchable\",\"kind\":\"scalar\",\"type\":\"String\",\"dbName\":\"_searchable\"},{\"name\":\"activityTemplates\",\"kind\":\"object\",\"type\":\"SafetyTaskActivityTemplate\",\"relationName\":\"SafetyTaskActivityToSafetyTaskActivityTemplate\"}],\"dbName\":null},\"SafetyTaskActivityTemplate\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"activityId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"activityEntity\",\"kind\":\"object\",\"type\":\"SafetyTaskActivity\",\"relationName\":\"SafetyTaskActivityToSafetyTaskActivityTemplate\"},{\"name\":\"templateId\",\"kind\":\"scalar\",\"type\":\"String\"}],\"dbName\":null},\"User\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"firstName\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"lastName\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"profileImageUrlId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"jobTitle\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"phone\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"email\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"subcontractor\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"subcontractorEntity\",\"kind\":\"object\",\"type\":\"SubcontractorAssignment\",\"relationName\":\"SubcontractorAssignmentToUser\"},{\"name\":\"pushTokens\",\"kind\":\"object\",\"type\":\"PushToken\",\"relationName\":\"PushTokenToUser\"},{\"name\":\"managerAssignments\",\"kind\":\"object\",\"type\":\"ManagerAssignment\",\"relationName\":\"ManagerAssignmentToUser\"},{\"name\":\"entityRoles\",\"kind\":\"object\",\"type\":\"EntityRole\",\"relationName\":\"EntityRoleToUser\"},{\"name\":\"role\",\"kind\":\"enum\",\"type\":\"Role\"},{\"name\":\"isActive\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"isSystem\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"company\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"companyEntity\",\"kind\":\"object\",\"type\":\"Company\",\"relationName\":\"CompanyToUser\"},{\"name\":\"heldPermits\",\"kind\":\"object\",\"type\":\"Permit\",\"relationName\":\"PermitHolder\"},{\"name\":\"approvedPermits\",\"kind\":\"object\",\"type\":\"Permit\",\"relationName\":\"PermitApprover\"},{\"name\":\"createdPermits\",\"kind\":\"object\",\"type\":\"Permit\",\"relationName\":\"PermitCreator\"},{\"name\":\"createdSafetyForms\",\"kind\":\"object\",\"type\":\"SafetyForm\",\"relationName\":\"SafetyFormCreatedBy\"},{\"name\":\"completedSafetyForms\",\"kind\":\"object\",\"type\":\"SafetyForm\",\"relationName\":\"SafetyFormCompletedBy\"},{\"name\":\"reportedWorkIncidents\",\"kind\":\"object\",\"type\":\"WorkIncident\",\"relationName\":\"WorkIncidentReportedBy\"},{\"name\":\"createdSafetyTasks\",\"kind\":\"object\",\"type\":\"SafetyTask\",\"relationName\":\"SafetyTaskCreatedBy\"},{\"name\":\"submittedSafetyTasks\",\"kind\":\"object\",\"type\":\"SafetyTask\",\"relationName\":\"SafetyTaskSubmittedBy\"},{\"name\":\"employee\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"employeeEntity\",\"kind\":\"object\",\"type\":\"Employee\",\"relationName\":\"UserEmployee\"},{\"name\":\"confirmedParticipants\",\"kind\":\"object\",\"type\":\"SafetyTaskParticipant\",\"relationName\":\"SafetyTaskParticipantConfirmedByUser\"},{\"name\":\"safetyTaskParticipants\",\"kind\":\"object\",\"type\":\"SafetyTaskParticipant\",\"relationName\":\"SafetyTaskParticipantUser\"},{\"name\":\"createdPermitTypeRules\",\"kind\":\"object\",\"type\":\"PermitTypeRule\",\"relationName\":\"PermitTypeRuleCreatedBy\"},{\"name\":\"createdConfigRevisions\",\"kind\":\"object\",\"type\":\"ConfigRevision\",\"relationName\":\"ConfigRevisionCreatedBy\"}],\"dbName\":null},\"SafetyTask\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"lastSubmittedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"type\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"relatedDate\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"dueDate\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"status\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"isDeleted\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"activityId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"templateInstanceId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"creationMethod\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"safetyTaskRuleID\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"safetyTaskHistory\",\"kind\":\"scalar\",\"type\":\"Json\"},{\"name\":\"rank\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"searchable\",\"kind\":\"scalar\",\"type\":\"String\",\"dbName\":\"_searchable\"},{\"name\":\"resolvedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\",\"dbName\":\"_resolvedAt\"},{\"name\":\"site\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"siteEntity\",\"kind\":\"object\",\"type\":\"Site\",\"relationName\":\"SafetyTaskToSite\"},{\"name\":\"subcontractor\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"subcontractorEntity\",\"kind\":\"object\",\"type\":\"SubcontractorAssignment\",\"relationName\":\"SafetyTaskToSubcontractorAssignment\"},{\"name\":\"createdBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdByEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"SafetyTaskCreatedBy\"},{\"name\":\"submittedBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"submittedByEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"SafetyTaskSubmittedBy\"},{\"name\":\"participants\",\"kind\":\"object\",\"type\":\"SafetyTaskParticipant\",\"relationName\":\"SafetyTaskToSafetyTaskParticipant\"},{\"name\":\"attachments\",\"kind\":\"object\",\"type\":\"SafetyTask_attachments\",\"relationName\":\"SafetyTaskToSafetyTask_attachments\"},{\"name\":\"meetings\",\"kind\":\"object\",\"type\":\"SafetyTaskMeeting\",\"relationName\":\"SafetyTaskToSafetyTaskMeeting\"},{\"name\":\"meetingAnalyses\",\"kind\":\"object\",\"type\":\"SafetyTaskMeetingAnalysis\",\"relationName\":\"SafetyTaskToSafetyTaskMeetingAnalysis\"}],\"dbName\":null},\"SafetyTask_attachments\":{\"fields\":[{\"name\":\"nodeId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"position\",\"kind\":\"scalar\",\"type\":\"Int\"},{\"name\":\"value\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"safetyTask\",\"kind\":\"object\",\"type\":\"SafetyTask\",\"relationName\":\"SafetyTaskToSafetyTask_attachments\"}],\"dbName\":null},\"SafetyTaskParticipant\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"safetyTask\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"safetyTaskEntity\",\"kind\":\"object\",\"type\":\"SafetyTask\",\"relationName\":\"SafetyTaskToSafetyTaskParticipant\"},{\"name\":\"employee\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"employeeEntity\",\"kind\":\"object\",\"type\":\"Employee\",\"relationName\":\"EmployeeToSafetyTaskParticipant\"},{\"name\":\"user\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"userEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"SafetyTaskParticipantUser\"},{\"name\":\"signedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"signature\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"signatureSource\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"isSignedAuto\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"isWorkerIdentityConfirmed\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"workerIdentityConfirmedBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"confirmedByEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"SafetyTaskParticipantConfirmedByUser\"},{\"name\":\"meetingParticipants\",\"kind\":\"object\",\"type\":\"SafetyTaskMeetingParticipant\",\"relationName\":\"SafetyTaskMeetingParticipantToSafetyTaskParticipant\"}],\"dbName\":null},\"Employee\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"firstName\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"lastName\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"identificationNumber\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"phone\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"profession\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"employeeImageUrlId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"professions\",\"kind\":\"object\",\"type\":\"Profession\",\"relationName\":\"EmployeeToProfession\"},{\"name\":\"sites\",\"kind\":\"object\",\"type\":\"SiteWorkActivityStatus\",\"relationName\":\"EmployeeToSiteWorkActivityStatus\"},{\"name\":\"user\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"UserEmployee\"},{\"name\":\"safetyTaskParticipants\",\"kind\":\"object\",\"type\":\"SafetyTaskParticipant\",\"relationName\":\"EmployeeToSafetyTaskParticipant\"},{\"name\":\"webPushSubscription\",\"kind\":\"scalar\",\"type\":\"Json\"}],\"dbName\":null},\"SiteWorkActivityStatus\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"site\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"siteEntity\",\"kind\":\"object\",\"type\":\"Site\",\"relationName\":\"SiteToSiteWorkActivityStatus\"},{\"name\":\"employee\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"employeeEntity\",\"kind\":\"object\",\"type\":\"Employee\",\"relationName\":\"EmployeeToSiteWorkActivityStatus\"},{\"name\":\"stickerNumber\",\"kind\":\"scalar\",\"type\":\"String\"}],\"dbName\":null},\"Profession\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"name\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"employee\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"employeeEntity\",\"kind\":\"object\",\"type\":\"Employee\",\"relationName\":\"EmployeeToProfession\"}],\"dbName\":null},\"SafetyTaskContentSummary\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"safetyTask\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"status\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"topics\",\"kind\":\"scalar\",\"type\":\"Json\"},{\"name\":\"generatedFromBaseline\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"aiConversation\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"meetings\",\"kind\":\"object\",\"type\":\"SafetyTaskMeeting\",\"relationName\":\"MeetingToContentSummary\"},{\"name\":\"scores\",\"kind\":\"object\",\"type\":\"SafetyTaskMeetingScore\",\"relationName\":\"SafetyTaskContentSummaryToSafetyTaskMeetingScore\"}],\"dbName\":null},\"Recording\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"startedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"stoppedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"}],\"dbName\":null},\"SafetyTaskMeetingScore\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"safetyTask\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"meeting\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"meetingEntity\",\"kind\":\"object\",\"type\":\"SafetyTaskMeeting\",\"relationName\":\"SafetyTaskMeetingToSafetyTaskMeetingScore\"},{\"name\":\"contentSummary\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"contentSummaryEntity\",\"kind\":\"object\",\"type\":\"SafetyTaskContentSummary\",\"relationName\":\"SafetyTaskContentSummaryToSafetyTaskMeetingScore\"},{\"name\":\"status\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"scoringPhase\",\"kind\":\"scalar\",\"type\":\"Int\"},{\"name\":\"result\",\"kind\":\"scalar\",\"type\":\"Json\"},{\"name\":\"aiConversation\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"coachResults\",\"kind\":\"object\",\"type\":\"SafetyTaskMeetingCoachResult\",\"relationName\":\"SafetyTaskMeetingCoachResultToSafetyTaskMeetingScore\"},{\"name\":\"analysis\",\"kind\":\"object\",\"type\":\"SafetyTaskMeetingAnalysis\",\"relationName\":\"AnalysisMeetingScore\"}],\"dbName\":null},\"SafetyTaskMeetingCoachResult\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"safetyTask\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"meetingScore\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"meetingScoreEntity\",\"kind\":\"object\",\"type\":\"SafetyTaskMeetingScore\",\"relationName\":\"SafetyTaskMeetingCoachResultToSafetyTaskMeetingScore\"},{\"name\":\"status\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"recommendations\",\"kind\":\"scalar\",\"type\":\"Json\"},{\"name\":\"aiConversation\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"analysis\",\"kind\":\"object\",\"type\":\"SafetyTaskMeetingAnalysis\",\"relationName\":\"AnalysisMeetingCoach\"}],\"dbName\":null},\"SafetyTaskMeetingAnalysis\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"safetyTask\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"safetyTaskEntity\",\"kind\":\"object\",\"type\":\"SafetyTask\",\"relationName\":\"SafetyTaskToSafetyTaskMeetingAnalysis\"},{\"name\":\"meeting\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"meetingEntity\",\"kind\":\"object\",\"type\":\"SafetyTaskMeeting\",\"relationName\":\"SafetyTaskMeetingToSafetyTaskMeetingAnalysis\"},{\"name\":\"status\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"pipelineState\",\"kind\":\"scalar\",\"type\":\"Json\"},{\"name\":\"summary\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"missedTopics\",\"kind\":\"scalar\",\"type\":\"Json\"},{\"name\":\"meetingScore\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"meetingScoreEntity\",\"kind\":\"object\",\"type\":\"SafetyTaskMeetingScore\",\"relationName\":\"AnalysisMeetingScore\"},{\"name\":\"meetingCoach\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"meetingCoachEntity\",\"kind\":\"object\",\"type\":\"SafetyTaskMeetingCoachResult\",\"relationName\":\"AnalysisMeetingCoach\"}],\"dbName\":null},\"AiJobResult\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"status\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"aiConversation\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"insights\",\"kind\":\"object\",\"type\":\"SafetyTasksInsight\",\"relationName\":\"AiJobResultToSafetyTasksInsight\"}],\"dbName\":null},\"SafetyTasksInsight\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"safetyTask\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"aiJobResult\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"aiJobResultEntity\",\"kind\":\"object\",\"type\":\"AiJobResult\",\"relationName\":\"AiJobResultToSafetyTasksInsight\"},{\"name\":\"title\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"description\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"relatedFieldKey\",\"kind\":\"scalar\",\"type\":\"String\"}],\"dbName\":null},\"PermitType\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"name\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"defaultTemplateId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"company\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"preset\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"source\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"rank\",\"kind\":\"scalar\",\"type\":\"String\",\"dbName\":\"_rank\"},{\"name\":\"searchable\",\"kind\":\"scalar\",\"type\":\"String\",\"dbName\":\"_searchable\"},{\"name\":\"companyEntity\",\"kind\":\"object\",\"type\":\"Company\",\"relationName\":\"CompanyToPermitType\"},{\"name\":\"presetEntity\",\"kind\":\"object\",\"type\":\"PermitTypePreset\",\"relationName\":\"PermitTypeToPermitTypePreset\"},{\"name\":\"assignments\",\"kind\":\"object\",\"type\":\"PermitTypeAssignment\",\"relationName\":\"PermitTypeToPermitTypeAssignment\"},{\"name\":\"rules\",\"kind\":\"object\",\"type\":\"PermitTypeRule\",\"relationName\":\"PermitTypeToPermitTypeRule\"},{\"name\":\"permits\",\"kind\":\"object\",\"type\":\"Permit\",\"relationName\":\"PermitToPermitType\"}],\"dbName\":null},\"PermitTypePreset\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"key\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"name\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"localization\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"templateId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"featureConfig\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"isActive\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"featureConfigEntity\",\"kind\":\"object\",\"type\":\"ConfigRevision\",\"relationName\":\"PresetFeatureConfig\"},{\"name\":\"permitTypes\",\"kind\":\"object\",\"type\":\"PermitType\",\"relationName\":\"PermitTypeToPermitTypePreset\"}],\"dbName\":null},\"PermitTypeRule\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"permitType\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"site\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"subcontractor\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"isActive\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"templateId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"featureConfig\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"permitTypeEntity\",\"kind\":\"object\",\"type\":\"PermitType\",\"relationName\":\"PermitTypeToPermitTypeRule\"},{\"name\":\"siteEntity\",\"kind\":\"object\",\"type\":\"Site\",\"relationName\":\"PermitTypeRuleToSite\"},{\"name\":\"subcontractorEntity\",\"kind\":\"object\",\"type\":\"SubcontractorAssignment\",\"relationName\":\"PermitTypeRuleToSubcontractorAssignment\"},{\"name\":\"createdByEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"PermitTypeRuleCreatedBy\"},{\"name\":\"featureConfigEntity\",\"kind\":\"object\",\"type\":\"ConfigRevision\",\"relationName\":\"PermitTypeRuleFeatureConfig\"},{\"name\":\"permits\",\"kind\":\"object\",\"type\":\"Permit\",\"relationName\":\"PermitToPermitTypeRule\"}],\"dbName\":null},\"ConfigRevision\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"createdBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"company\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"kind\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"data\",\"kind\":\"scalar\",\"type\":\"Json\"},{\"name\":\"basedOn\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdByEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"ConfigRevisionCreatedBy\"},{\"name\":\"companyEntity\",\"kind\":\"object\",\"type\":\"Company\",\"relationName\":\"CompanyToConfigRevision\"},{\"name\":\"basedOnEntity\",\"kind\":\"object\",\"type\":\"ConfigRevision\",\"relationName\":\"ConfigRevisionBasedOn\"},{\"name\":\"derived\",\"kind\":\"object\",\"type\":\"ConfigRevision\",\"relationName\":\"ConfigRevisionBasedOn\"},{\"name\":\"presets\",\"kind\":\"object\",\"type\":\"PermitTypePreset\",\"relationName\":\"PresetFeatureConfig\"},{\"name\":\"rules\",\"kind\":\"object\",\"type\":\"PermitTypeRule\",\"relationName\":\"PermitTypeRuleFeatureConfig\"},{\"name\":\"companyFeatureConfigs\",\"kind\":\"object\",\"type\":\"CompanyFeatureConfig\",\"relationName\":\"CompanyFeatureConfigToConfigRevision\"}],\"dbName\":null},\"PermitTypeAssignment\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"permitType\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"company\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"templateId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"isActive\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"typeEntity\",\"kind\":\"object\",\"type\":\"PermitType\",\"relationName\":\"PermitTypeToPermitTypeAssignment\"}],\"dbName\":null},\"Permit\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"site\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"company\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"permitType\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"permitTypeEntity\",\"kind\":\"object\",\"type\":\"PermitType\",\"relationName\":\"PermitToPermitType\"},{\"name\":\"rule\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"ruleEntity\",\"kind\":\"object\",\"type\":\"PermitTypeRule\",\"relationName\":\"PermitToPermitTypeRule\"},{\"name\":\"serial\",\"kind\":\"scalar\",\"type\":\"Int\"},{\"name\":\"serialNumber\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"status\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"creationMethod\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"templateInstanceId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"subcontractor\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"startsAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"endsAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"location\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"permitHolder\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"approvedBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"rank\",\"kind\":\"scalar\",\"type\":\"String\",\"dbName\":\"_rank\"},{\"name\":\"searchable\",\"kind\":\"scalar\",\"type\":\"String\",\"dbName\":\"_searchable\"},{\"name\":\"siteEntity\",\"kind\":\"object\",\"type\":\"Site\",\"relationName\":\"PermitToSite\"},{\"name\":\"subcontractorEntity\",\"kind\":\"object\",\"type\":\"SubcontractorAssignment\",\"relationName\":\"PermitToSubcontractorAssignment\"},{\"name\":\"permitHolderEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"PermitHolder\"},{\"name\":\"approverEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"PermitApprover\"},{\"name\":\"createdByEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"PermitCreator\"}],\"dbName\":null},\"PushToken\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"token\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"user\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"userEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"PushTokenToUser\"}],\"dbName\":null},\"SafetyFormType\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"name\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"company\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"templateId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"accessTier\",\"kind\":\"enum\",\"type\":\"SafetyFormAccessTier\"},{\"name\":\"isActive\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"archivedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"forms\",\"kind\":\"object\",\"type\":\"SafetyForm\",\"relationName\":\"SafetyFormToSafetyFormType\"}],\"dbName\":null},\"SafetyForm\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"serial\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"formType\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"site\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"company\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"subcontractor\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"templateInstanceId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"creationMethod\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"status\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"completedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"completedBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"rank\",\"kind\":\"scalar\",\"type\":\"String\",\"dbName\":\"_rank\"},{\"name\":\"searchable\",\"kind\":\"scalar\",\"type\":\"String\",\"dbName\":\"_searchable\"},{\"name\":\"deletedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"formTypeEntity\",\"kind\":\"object\",\"type\":\"SafetyFormType\",\"relationName\":\"SafetyFormToSafetyFormType\"},{\"name\":\"siteEntity\",\"kind\":\"object\",\"type\":\"Site\",\"relationName\":\"SafetyFormToSite\"},{\"name\":\"subcontractorEntity\",\"kind\":\"object\",\"type\":\"SubcontractorAssignment\",\"relationName\":\"SafetyFormToSubcontractorAssignment\"},{\"name\":\"createdByEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"SafetyFormCreatedBy\"},{\"name\":\"completedByEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"SafetyFormCompletedBy\"}],\"dbName\":null},\"IncidentType\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"company\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"name\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"templateId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"isActive\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"archivedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"companyEntity\",\"kind\":\"object\",\"type\":\"Company\",\"relationName\":\"CompanyToIncidentType\"},{\"name\":\"workIncidents\",\"kind\":\"object\",\"type\":\"WorkIncident\",\"relationName\":\"IncidentTypeToWorkIncident\"}],\"dbName\":null},\"WorkIncident\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"archivedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"isArchived\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"isDeleted\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"site\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"company\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"subcontractor\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"incidentType\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"serial\",\"kind\":\"scalar\",\"type\":\"Int\"},{\"name\":\"serialNumber\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"templateInstanceId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"creationMethod\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"workflowVersion\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"workflowStatus\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"date\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"status\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"reportedBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"reportedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"siteEntity\",\"kind\":\"object\",\"type\":\"Site\",\"relationName\":\"SiteToWorkIncident\"},{\"name\":\"companyEntity\",\"kind\":\"object\",\"type\":\"Company\",\"relationName\":\"CompanyToWorkIncident\"},{\"name\":\"subcontractorEntity\",\"kind\":\"object\",\"type\":\"SubcontractorAssignment\",\"relationName\":\"SubcontractorAssignmentToWorkIncident\"},{\"name\":\"incidentTypeEntity\",\"kind\":\"object\",\"type\":\"IncidentType\",\"relationName\":\"IncidentTypeToWorkIncident\"},{\"name\":\"reportedByEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"WorkIncidentReportedBy\"}],\"dbName\":null},\"Site\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"name\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"timezone\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"ownerCompany\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"companyEntity\",\"kind\":\"object\",\"type\":\"Company\",\"relationName\":\"CompanyToSite\"},{\"name\":\"address\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"addressEntity\",\"kind\":\"object\",\"type\":\"Address\",\"relationName\":\"AddressToSite\"},{\"name\":\"inactive\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"siteSettings\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"safetyTaskRules\",\"kind\":\"scalar\",\"type\":\"Json\"},{\"name\":\"managerAssignments\",\"kind\":\"object\",\"type\":\"ManagerAssignment\",\"relationName\":\"ManagerAssignmentToSite\"},{\"name\":\"permits\",\"kind\":\"object\",\"type\":\"Permit\",\"relationName\":\"PermitToSite\"},{\"name\":\"safetyForms\",\"kind\":\"object\",\"type\":\"SafetyForm\",\"relationName\":\"SafetyFormToSite\"},{\"name\":\"workIncidents\",\"kind\":\"object\",\"type\":\"WorkIncident\",\"relationName\":\"SiteToWorkIncident\"},{\"name\":\"safetyTasks\",\"kind\":\"object\",\"type\":\"SafetyTask\",\"relationName\":\"SafetyTaskToSite\"},{\"name\":\"subcontractorToSites\",\"kind\":\"object\",\"type\":\"SubcontractorToSite\",\"relationName\":\"SiteToSubcontractorToSite\"},{\"name\":\"employees\",\"kind\":\"object\",\"type\":\"SiteWorkActivityStatus\",\"relationName\":\"SiteToSiteWorkActivityStatus\"},{\"name\":\"permitTypeRules\",\"kind\":\"object\",\"type\":\"PermitTypeRule\",\"relationName\":\"PermitTypeRuleToSite\"}],\"dbName\":null},\"Company\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"name\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"companySettings\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"logoUrlId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"localization\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"isDemo\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"sites\",\"kind\":\"object\",\"type\":\"Site\",\"relationName\":\"CompanyToSite\"},{\"name\":\"featureConfigs\",\"kind\":\"object\",\"type\":\"CompanyFeatureConfig\",\"relationName\":\"CompanyToCompanyFeatureConfig\"},{\"name\":\"permitTypes\",\"kind\":\"object\",\"type\":\"PermitType\",\"relationName\":\"CompanyToPermitType\"},{\"name\":\"incidentTypes\",\"kind\":\"object\",\"type\":\"IncidentType\",\"relationName\":\"CompanyToIncidentType\"},{\"name\":\"workIncidents\",\"kind\":\"object\",\"type\":\"WorkIncident\",\"relationName\":\"CompanyToWorkIncident\"},{\"name\":\"configRevisions\",\"kind\":\"object\",\"type\":\"ConfigRevision\",\"relationName\":\"CompanyToConfigRevision\"},{\"name\":\"templateAssignments\",\"kind\":\"object\",\"type\":\"TemplateAssignment\",\"relationName\":\"CompanyToTemplateAssignment\"},{\"name\":\"safetyTaskActivities\",\"kind\":\"object\",\"type\":\"SafetyTaskActivity\",\"relationName\":\"CompanyToSafetyTaskActivity\"},{\"name\":\"users\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"CompanyToUser\"}],\"dbName\":null},\"TemplateAssignment\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"templateId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"company\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"companyEntity\",\"kind\":\"object\",\"type\":\"Company\",\"relationName\":\"CompanyToTemplateAssignment\"},{\"name\":\"feature\",\"kind\":\"scalar\",\"type\":\"String\"}],\"dbName\":null},\"Address\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"city\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"street\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"houseNumber\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"coordinates\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"sites\",\"kind\":\"object\",\"type\":\"Site\",\"relationName\":\"AddressToSite\"}],\"dbName\":null},\"SubcontractorAssignment\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"name\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"professions\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"permits\",\"kind\":\"object\",\"type\":\"Permit\",\"relationName\":\"PermitToSubcontractorAssignment\"},{\"name\":\"safetyForms\",\"kind\":\"object\",\"type\":\"SafetyForm\",\"relationName\":\"SafetyFormToSubcontractorAssignment\"},{\"name\":\"workIncidents\",\"kind\":\"object\",\"type\":\"WorkIncident\",\"relationName\":\"SubcontractorAssignmentToWorkIncident\"},{\"name\":\"safetyTasks\",\"kind\":\"object\",\"type\":\"SafetyTask\",\"relationName\":\"SafetyTaskToSubcontractorAssignment\"},{\"name\":\"subcontractorToSites\",\"kind\":\"object\",\"type\":\"SubcontractorToSite\",\"relationName\":\"SubcontractorAssignmentToSubcontractorToSite\"},{\"name\":\"permitTypeRules\",\"kind\":\"object\",\"type\":\"PermitTypeRule\",\"relationName\":\"PermitTypeRuleToSubcontractorAssignment\"},{\"name\":\"users\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"SubcontractorAssignmentToUser\"},{\"name\":\"managerAssignments\",\"kind\":\"object\",\"type\":\"ManagerAssignment\",\"relationName\":\"ManagerAssignmentToSubcontractorAssignment\"}],\"dbName\":null},\"SubcontractorToSite\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"lastPresenceDate\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"site\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"siteEntity\",\"kind\":\"object\",\"type\":\"Site\",\"relationName\":\"SiteToSubcontractorToSite\"},{\"name\":\"subcontractor\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"subcontractorEntity\",\"kind\":\"object\",\"type\":\"SubcontractorAssignment\",\"relationName\":\"SubcontractorAssignmentToSubcontractorToSite\"}],\"dbName\":null},\"RiskParameterScore\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"entityId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"entityType\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"parameter\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"relatedDate\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"explanationData\",\"kind\":\"scalar\",\"type\":\"Json\"}],\"dbName\":null},\"CompanyFeatureConfig\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"companyId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"company\",\"kind\":\"object\",\"type\":\"Company\",\"relationName\":\"CompanyToCompanyFeatureConfig\"},{\"name\":\"featureName\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"config\",\"kind\":\"scalar\",\"type\":\"Json\"},{\"name\":\"configRevision\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"configRevisionEntity\",\"kind\":\"object\",\"type\":\"ConfigRevision\",\"relationName\":\"CompanyFeatureConfigToConfigRevision\"}],\"dbName\":null},\"EntityHistory\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"entityId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"entityName\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"action\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"oldState\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"newState\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"extraData\",\"kind\":\"scalar\",\"type\":\"Json\"},{\"name\":\"userId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"companyId\",\"kind\":\"scalar\",\"type\":\"String\"}],\"dbName\":null},\"EntityRole\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"isDeleted\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"entityId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"entityType\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"roleName\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"userId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"user\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"EntityRoleToUser\"}],\"dbName\":null},\"EntityLink\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"createdBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"deletedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"deletedBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"entityAType\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"entityAId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"entityBType\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"entityBId\",\"kind\":\"scalar\",\"type\":\"String\"}],\"dbName\":null},\"ManagerAssignment\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"manager\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"site\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"managerEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"ManagerAssignmentToUser\"},{\"name\":\"siteEntity\",\"kind\":\"object\",\"type\":\"Site\",\"relationName\":\"ManagerAssignmentToSite\"},{\"name\":\"subcontractor\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"subcontractorEntity\",\"kind\":\"object\",\"type\":\"SubcontractorAssignment\",\"relationName\":\"ManagerAssignmentToSubcontractorAssignment\"},{\"name\":\"active\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"jobTitle\",\"kind\":\"scalar\",\"type\":\"String\"}],\"dbName\":null}},\"enums\":{},\"types\":{}}")
+config.runtimeDataModel = JSON.parse("{\"models\":{\"SafetyTaskMeeting\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"safetyTask\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"safetyTaskEntity\",\"kind\":\"object\",\"type\":\"SafetyTask\",\"relationName\":\"SafetyTaskToSafetyTaskMeeting\"},{\"name\":\"contentSummary\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"contentSummaryEntity\",\"kind\":\"object\",\"type\":\"SafetyTaskContentSummary\",\"relationName\":\"MeetingToContentSummary\"},{\"name\":\"recordingId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"status\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"recordedBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"durationMs\",\"kind\":\"scalar\",\"type\":\"Int\"},{\"name\":\"meetingState\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"participants\",\"kind\":\"object\",\"type\":\"SafetyTaskMeetingParticipant\",\"relationName\":\"SafetyTaskMeetingToSafetyTaskMeetingParticipant\"},{\"name\":\"scores\",\"kind\":\"object\",\"type\":\"SafetyTaskMeetingScore\",\"relationName\":\"SafetyTaskMeetingToSafetyTaskMeetingScore\"},{\"name\":\"analyses\",\"kind\":\"object\",\"type\":\"SafetyTaskMeetingAnalysis\",\"relationName\":\"SafetyTaskMeetingToSafetyTaskMeetingAnalysis\"}],\"dbName\":null},\"SafetyTaskMeetingParticipant\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"meeting\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"meetingEntity\",\"kind\":\"object\",\"type\":\"SafetyTaskMeeting\",\"relationName\":\"SafetyTaskMeetingToSafetyTaskMeetingParticipant\"},{\"name\":\"safetyTaskParticipant\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"participantEntity\",\"kind\":\"object\",\"type\":\"SafetyTaskParticipant\",\"relationName\":\"SafetyTaskMeetingParticipantToSafetyTaskParticipant\"}],\"dbName\":null},\"SafetyTaskActivity\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"name\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"isActive\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"isDeleted\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"relatedSafetyTaskTypes\",\"kind\":\"scalar\",\"type\":\"Json\"},{\"name\":\"company\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"companyEntity\",\"kind\":\"object\",\"type\":\"Company\",\"relationName\":\"CompanyToSafetyTaskActivity\"},{\"name\":\"searchable\",\"kind\":\"scalar\",\"type\":\"String\",\"dbName\":\"_searchable\"},{\"name\":\"activityTemplates\",\"kind\":\"object\",\"type\":\"SafetyTaskActivityTemplate\",\"relationName\":\"SafetyTaskActivityToSafetyTaskActivityTemplate\"}],\"dbName\":null},\"SafetyTaskActivityTemplate\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"activityId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"activityEntity\",\"kind\":\"object\",\"type\":\"SafetyTaskActivity\",\"relationName\":\"SafetyTaskActivityToSafetyTaskActivityTemplate\"},{\"name\":\"templateId\",\"kind\":\"scalar\",\"type\":\"String\"}],\"dbName\":null},\"User\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"firstName\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"lastName\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"profileImageUrlId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"jobTitle\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"phone\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"email\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"subcontractor\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"subcontractorEntity\",\"kind\":\"object\",\"type\":\"SubcontractorAssignment\",\"relationName\":\"SubcontractorAssignmentToUser\"},{\"name\":\"pushTokens\",\"kind\":\"object\",\"type\":\"PushToken\",\"relationName\":\"PushTokenToUser\"},{\"name\":\"managerAssignments\",\"kind\":\"object\",\"type\":\"ManagerAssignment\",\"relationName\":\"ManagerAssignmentToUser\"},{\"name\":\"entityRoles\",\"kind\":\"object\",\"type\":\"EntityRole\",\"relationName\":\"EntityRoleToUser\"},{\"name\":\"role\",\"kind\":\"enum\",\"type\":\"Role\"},{\"name\":\"isActive\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"isSystem\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"company\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"companyEntity\",\"kind\":\"object\",\"type\":\"Company\",\"relationName\":\"CompanyToUser\"},{\"name\":\"heldPermits\",\"kind\":\"object\",\"type\":\"Permit\",\"relationName\":\"PermitHolder\"},{\"name\":\"approvedPermits\",\"kind\":\"object\",\"type\":\"Permit\",\"relationName\":\"PermitApprover\"},{\"name\":\"createdPermits\",\"kind\":\"object\",\"type\":\"Permit\",\"relationName\":\"PermitCreator\"},{\"name\":\"createdSafetyForms\",\"kind\":\"object\",\"type\":\"SafetyForm\",\"relationName\":\"SafetyFormCreatedBy\"},{\"name\":\"completedSafetyForms\",\"kind\":\"object\",\"type\":\"SafetyForm\",\"relationName\":\"SafetyFormCompletedBy\"},{\"name\":\"reportedWorkIncidents\",\"kind\":\"object\",\"type\":\"WorkIncident\",\"relationName\":\"WorkIncidentReportedBy\"},{\"name\":\"createdSafetyTasks\",\"kind\":\"object\",\"type\":\"SafetyTask\",\"relationName\":\"SafetyTaskCreatedBy\"},{\"name\":\"submittedSafetyTasks\",\"kind\":\"object\",\"type\":\"SafetyTask\",\"relationName\":\"SafetyTaskSubmittedBy\"},{\"name\":\"employee\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"employeeEntity\",\"kind\":\"object\",\"type\":\"Employee\",\"relationName\":\"UserEmployee\"},{\"name\":\"confirmedParticipants\",\"kind\":\"object\",\"type\":\"SafetyTaskParticipant\",\"relationName\":\"SafetyTaskParticipantConfirmedByUser\"},{\"name\":\"safetyTaskParticipants\",\"kind\":\"object\",\"type\":\"SafetyTaskParticipant\",\"relationName\":\"SafetyTaskParticipantUser\"},{\"name\":\"createdPermitTypeRules\",\"kind\":\"object\",\"type\":\"PermitTypeRule\",\"relationName\":\"PermitTypeRuleCreatedBy\"},{\"name\":\"createdConfigRevisions\",\"kind\":\"object\",\"type\":\"ConfigRevision\",\"relationName\":\"ConfigRevisionCreatedBy\"}],\"dbName\":null},\"SafetyTask\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"lastSubmittedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"type\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"relatedDate\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"dueDate\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"status\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"isDeleted\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"activityId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"templateInstanceId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"creationMethod\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"safetyTaskRuleID\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"safetyTaskHistory\",\"kind\":\"scalar\",\"type\":\"Json\"},{\"name\":\"rank\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"searchable\",\"kind\":\"scalar\",\"type\":\"String\",\"dbName\":\"_searchable\"},{\"name\":\"resolvedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\",\"dbName\":\"_resolvedAt\"},{\"name\":\"site\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"siteEntity\",\"kind\":\"object\",\"type\":\"Site\",\"relationName\":\"SafetyTaskToSite\"},{\"name\":\"subcontractor\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"subcontractorEntity\",\"kind\":\"object\",\"type\":\"SubcontractorAssignment\",\"relationName\":\"SafetyTaskToSubcontractorAssignment\"},{\"name\":\"createdBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdByEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"SafetyTaskCreatedBy\"},{\"name\":\"submittedBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"submittedByEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"SafetyTaskSubmittedBy\"},{\"name\":\"participants\",\"kind\":\"object\",\"type\":\"SafetyTaskParticipant\",\"relationName\":\"SafetyTaskToSafetyTaskParticipant\"},{\"name\":\"attachments\",\"kind\":\"object\",\"type\":\"SafetyTask_attachments\",\"relationName\":\"SafetyTaskToSafetyTask_attachments\"},{\"name\":\"meetings\",\"kind\":\"object\",\"type\":\"SafetyTaskMeeting\",\"relationName\":\"SafetyTaskToSafetyTaskMeeting\"},{\"name\":\"meetingAnalyses\",\"kind\":\"object\",\"type\":\"SafetyTaskMeetingAnalysis\",\"relationName\":\"SafetyTaskToSafetyTaskMeetingAnalysis\"}],\"dbName\":null},\"SafetyTask_attachments\":{\"fields\":[{\"name\":\"nodeId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"position\",\"kind\":\"scalar\",\"type\":\"Int\"},{\"name\":\"value\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"safetyTask\",\"kind\":\"object\",\"type\":\"SafetyTask\",\"relationName\":\"SafetyTaskToSafetyTask_attachments\"}],\"dbName\":null},\"SafetyTaskParticipant\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"safetyTask\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"safetyTaskEntity\",\"kind\":\"object\",\"type\":\"SafetyTask\",\"relationName\":\"SafetyTaskToSafetyTaskParticipant\"},{\"name\":\"employee\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"employeeEntity\",\"kind\":\"object\",\"type\":\"Employee\",\"relationName\":\"EmployeeToSafetyTaskParticipant\"},{\"name\":\"user\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"userEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"SafetyTaskParticipantUser\"},{\"name\":\"signedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"signature\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"signatureSource\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"isSignedAuto\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"isWorkerIdentityConfirmed\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"workerIdentityConfirmedBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"confirmedByEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"SafetyTaskParticipantConfirmedByUser\"},{\"name\":\"meetingParticipants\",\"kind\":\"object\",\"type\":\"SafetyTaskMeetingParticipant\",\"relationName\":\"SafetyTaskMeetingParticipantToSafetyTaskParticipant\"}],\"dbName\":null},\"Employee\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"firstName\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"lastName\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"identificationNumber\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"phone\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"profession\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"employeeImageUrlId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"professions\",\"kind\":\"object\",\"type\":\"Profession\",\"relationName\":\"EmployeeToProfession\"},{\"name\":\"sites\",\"kind\":\"object\",\"type\":\"SiteWorkActivityStatus\",\"relationName\":\"EmployeeToSiteWorkActivityStatus\"},{\"name\":\"user\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"UserEmployee\"},{\"name\":\"safetyTaskParticipants\",\"kind\":\"object\",\"type\":\"SafetyTaskParticipant\",\"relationName\":\"EmployeeToSafetyTaskParticipant\"},{\"name\":\"webPushSubscription\",\"kind\":\"scalar\",\"type\":\"Json\"}],\"dbName\":null},\"SiteWorkActivityStatus\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"site\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"siteEntity\",\"kind\":\"object\",\"type\":\"Site\",\"relationName\":\"SiteToSiteWorkActivityStatus\"},{\"name\":\"employee\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"employeeEntity\",\"kind\":\"object\",\"type\":\"Employee\",\"relationName\":\"EmployeeToSiteWorkActivityStatus\"},{\"name\":\"stickerNumber\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"subcontractorId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"C_presentOnSite\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"attendanceStatuses\",\"kind\":\"object\",\"type\":\"AttendanceStatus\",\"relationName\":\"AttendanceStatusToSiteWorkActivityStatus\"},{\"name\":\"attendancesDaily\",\"kind\":\"object\",\"type\":\"AttendanceDaily\",\"relationName\":\"AttendanceDailyToSiteWorkActivityStatus\"}],\"dbName\":null},\"AttendanceDaily\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"site\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"siteEntity\",\"kind\":\"object\",\"type\":\"Site\",\"relationName\":\"AttendanceDailyToSite\"},{\"name\":\"siteWorkActivityStatus\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"siteWorkActivityStatusEntity\",\"kind\":\"object\",\"type\":\"SiteWorkActivityStatus\",\"relationName\":\"AttendanceDailyToSiteWorkActivityStatus\"},{\"name\":\"day\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"firstStartTime\",\"kind\":\"scalar\",\"type\":\"String\"}],\"dbName\":null},\"AttendanceStatus\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"reportDate\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"siteWorkActivityStatus\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"siteWorkActivityStatusEntity\",\"kind\":\"object\",\"type\":\"SiteWorkActivityStatus\",\"relationName\":\"AttendanceStatusToSiteWorkActivityStatus\"},{\"name\":\"status\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"reportedBySystemReason\",\"kind\":\"scalar\",\"type\":\"String\"}],\"dbName\":null},\"Profession\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"name\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"employee\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"employeeEntity\",\"kind\":\"object\",\"type\":\"Employee\",\"relationName\":\"EmployeeToProfession\"}],\"dbName\":null},\"SafetyTaskContentSummary\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"safetyTask\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"status\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"topics\",\"kind\":\"scalar\",\"type\":\"Json\"},{\"name\":\"generatedFromBaseline\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"aiConversation\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"meetings\",\"kind\":\"object\",\"type\":\"SafetyTaskMeeting\",\"relationName\":\"MeetingToContentSummary\"},{\"name\":\"scores\",\"kind\":\"object\",\"type\":\"SafetyTaskMeetingScore\",\"relationName\":\"SafetyTaskContentSummaryToSafetyTaskMeetingScore\"}],\"dbName\":null},\"Recording\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"startedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"stoppedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"}],\"dbName\":null},\"SafetyTaskMeetingScore\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"safetyTask\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"meeting\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"meetingEntity\",\"kind\":\"object\",\"type\":\"SafetyTaskMeeting\",\"relationName\":\"SafetyTaskMeetingToSafetyTaskMeetingScore\"},{\"name\":\"contentSummary\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"contentSummaryEntity\",\"kind\":\"object\",\"type\":\"SafetyTaskContentSummary\",\"relationName\":\"SafetyTaskContentSummaryToSafetyTaskMeetingScore\"},{\"name\":\"status\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"scoringPhase\",\"kind\":\"scalar\",\"type\":\"Int\"},{\"name\":\"result\",\"kind\":\"scalar\",\"type\":\"Json\"},{\"name\":\"aiConversation\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"coachResults\",\"kind\":\"object\",\"type\":\"SafetyTaskMeetingCoachResult\",\"relationName\":\"SafetyTaskMeetingCoachResultToSafetyTaskMeetingScore\"},{\"name\":\"analysis\",\"kind\":\"object\",\"type\":\"SafetyTaskMeetingAnalysis\",\"relationName\":\"AnalysisMeetingScore\"}],\"dbName\":null},\"SafetyTaskMeetingCoachResult\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"safetyTask\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"meetingScore\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"meetingScoreEntity\",\"kind\":\"object\",\"type\":\"SafetyTaskMeetingScore\",\"relationName\":\"SafetyTaskMeetingCoachResultToSafetyTaskMeetingScore\"},{\"name\":\"status\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"recommendations\",\"kind\":\"scalar\",\"type\":\"Json\"},{\"name\":\"aiConversation\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"analysis\",\"kind\":\"object\",\"type\":\"SafetyTaskMeetingAnalysis\",\"relationName\":\"AnalysisMeetingCoach\"}],\"dbName\":null},\"SafetyTaskMeetingAnalysis\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"safetyTask\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"safetyTaskEntity\",\"kind\":\"object\",\"type\":\"SafetyTask\",\"relationName\":\"SafetyTaskToSafetyTaskMeetingAnalysis\"},{\"name\":\"meeting\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"meetingEntity\",\"kind\":\"object\",\"type\":\"SafetyTaskMeeting\",\"relationName\":\"SafetyTaskMeetingToSafetyTaskMeetingAnalysis\"},{\"name\":\"status\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"pipelineState\",\"kind\":\"scalar\",\"type\":\"Json\"},{\"name\":\"summary\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"missedTopics\",\"kind\":\"scalar\",\"type\":\"Json\"},{\"name\":\"meetingScore\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"meetingScoreEntity\",\"kind\":\"object\",\"type\":\"SafetyTaskMeetingScore\",\"relationName\":\"AnalysisMeetingScore\"},{\"name\":\"meetingCoach\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"meetingCoachEntity\",\"kind\":\"object\",\"type\":\"SafetyTaskMeetingCoachResult\",\"relationName\":\"AnalysisMeetingCoach\"}],\"dbName\":null},\"AiJobResult\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"status\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"aiConversation\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"insights\",\"kind\":\"object\",\"type\":\"SafetyTasksInsight\",\"relationName\":\"AiJobResultToSafetyTasksInsight\"}],\"dbName\":null},\"SafetyTasksInsight\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"safetyTask\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"aiJobResult\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"aiJobResultEntity\",\"kind\":\"object\",\"type\":\"AiJobResult\",\"relationName\":\"AiJobResultToSafetyTasksInsight\"},{\"name\":\"title\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"description\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"relatedFieldKey\",\"kind\":\"scalar\",\"type\":\"String\"}],\"dbName\":null},\"PermitType\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"name\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"company\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"preset\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"source\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"rank\",\"kind\":\"scalar\",\"type\":\"String\",\"dbName\":\"_rank\"},{\"name\":\"searchable\",\"kind\":\"scalar\",\"type\":\"String\",\"dbName\":\"_searchable\"},{\"name\":\"companyEntity\",\"kind\":\"object\",\"type\":\"Company\",\"relationName\":\"CompanyToPermitType\"},{\"name\":\"presetEntity\",\"kind\":\"object\",\"type\":\"PermitTypePreset\",\"relationName\":\"PermitTypeToPermitTypePreset\"},{\"name\":\"rules\",\"kind\":\"object\",\"type\":\"PermitTypeRule\",\"relationName\":\"PermitTypeToPermitTypeRule\"},{\"name\":\"permits\",\"kind\":\"object\",\"type\":\"Permit\",\"relationName\":\"PermitToPermitType\"}],\"dbName\":null},\"PermitTypePreset\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"key\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"name\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"localization\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"templateId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"featureConfig\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"isActive\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"featureConfigEntity\",\"kind\":\"object\",\"type\":\"ConfigRevision\",\"relationName\":\"PresetFeatureConfig\"},{\"name\":\"permitTypes\",\"kind\":\"object\",\"type\":\"PermitType\",\"relationName\":\"PermitTypeToPermitTypePreset\"}],\"dbName\":null},\"PermitTypeRule\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"permitType\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"site\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"subcontractor\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"isActive\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"templateId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"featureConfig\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"permitTypeEntity\",\"kind\":\"object\",\"type\":\"PermitType\",\"relationName\":\"PermitTypeToPermitTypeRule\"},{\"name\":\"siteEntity\",\"kind\":\"object\",\"type\":\"Site\",\"relationName\":\"PermitTypeRuleToSite\"},{\"name\":\"subcontractorEntity\",\"kind\":\"object\",\"type\":\"SubcontractorAssignment\",\"relationName\":\"PermitTypeRuleToSubcontractorAssignment\"},{\"name\":\"createdByEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"PermitTypeRuleCreatedBy\"},{\"name\":\"featureConfigEntity\",\"kind\":\"object\",\"type\":\"ConfigRevision\",\"relationName\":\"PermitTypeRuleFeatureConfig\"},{\"name\":\"permits\",\"kind\":\"object\",\"type\":\"Permit\",\"relationName\":\"PermitToPermitTypeRule\"}],\"dbName\":null},\"ConfigRevision\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"createdBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"company\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"kind\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"data\",\"kind\":\"scalar\",\"type\":\"Json\"},{\"name\":\"basedOn\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdByEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"ConfigRevisionCreatedBy\"},{\"name\":\"companyEntity\",\"kind\":\"object\",\"type\":\"Company\",\"relationName\":\"CompanyToConfigRevision\"},{\"name\":\"basedOnEntity\",\"kind\":\"object\",\"type\":\"ConfigRevision\",\"relationName\":\"ConfigRevisionBasedOn\"},{\"name\":\"derived\",\"kind\":\"object\",\"type\":\"ConfigRevision\",\"relationName\":\"ConfigRevisionBasedOn\"},{\"name\":\"presets\",\"kind\":\"object\",\"type\":\"PermitTypePreset\",\"relationName\":\"PresetFeatureConfig\"},{\"name\":\"rules\",\"kind\":\"object\",\"type\":\"PermitTypeRule\",\"relationName\":\"PermitTypeRuleFeatureConfig\"},{\"name\":\"companyFeatureConfigs\",\"kind\":\"object\",\"type\":\"CompanyFeatureConfig\",\"relationName\":\"CompanyFeatureConfigToConfigRevision\"}],\"dbName\":null},\"Permit\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"site\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"company\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"permitType\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"permitTypeEntity\",\"kind\":\"object\",\"type\":\"PermitType\",\"relationName\":\"PermitToPermitType\"},{\"name\":\"rule\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"ruleEntity\",\"kind\":\"object\",\"type\":\"PermitTypeRule\",\"relationName\":\"PermitToPermitTypeRule\"},{\"name\":\"serial\",\"kind\":\"scalar\",\"type\":\"Int\"},{\"name\":\"serialNumber\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"status\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"creationMethod\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"templateInstanceId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"subcontractor\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"startsAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"endsAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"location\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"permitHolder\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"approvedBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"rank\",\"kind\":\"scalar\",\"type\":\"String\",\"dbName\":\"_rank\"},{\"name\":\"searchable\",\"kind\":\"scalar\",\"type\":\"String\",\"dbName\":\"_searchable\"},{\"name\":\"siteEntity\",\"kind\":\"object\",\"type\":\"Site\",\"relationName\":\"PermitToSite\"},{\"name\":\"subcontractorEntity\",\"kind\":\"object\",\"type\":\"SubcontractorAssignment\",\"relationName\":\"PermitToSubcontractorAssignment\"},{\"name\":\"permitHolderEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"PermitHolder\"},{\"name\":\"approverEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"PermitApprover\"},{\"name\":\"createdByEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"PermitCreator\"}],\"dbName\":null},\"PushToken\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"token\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"user\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"userEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"PushTokenToUser\"}],\"dbName\":null},\"SafetyFormType\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"name\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"company\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"templateId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"accessTier\",\"kind\":\"enum\",\"type\":\"SafetyFormAccessTier\"},{\"name\":\"isActive\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"archivedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"forms\",\"kind\":\"object\",\"type\":\"SafetyForm\",\"relationName\":\"SafetyFormToSafetyFormType\"}],\"dbName\":null},\"SafetyForm\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"serial\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"formType\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"site\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"company\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"subcontractor\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"templateInstanceId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"creationMethod\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"status\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"completedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"completedBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"rank\",\"kind\":\"scalar\",\"type\":\"String\",\"dbName\":\"_rank\"},{\"name\":\"searchable\",\"kind\":\"scalar\",\"type\":\"String\",\"dbName\":\"_searchable\"},{\"name\":\"deletedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"formTypeEntity\",\"kind\":\"object\",\"type\":\"SafetyFormType\",\"relationName\":\"SafetyFormToSafetyFormType\"},{\"name\":\"siteEntity\",\"kind\":\"object\",\"type\":\"Site\",\"relationName\":\"SafetyFormToSite\"},{\"name\":\"subcontractorEntity\",\"kind\":\"object\",\"type\":\"SubcontractorAssignment\",\"relationName\":\"SafetyFormToSubcontractorAssignment\"},{\"name\":\"createdByEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"SafetyFormCreatedBy\"},{\"name\":\"completedByEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"SafetyFormCompletedBy\"}],\"dbName\":null},\"IncidentType\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"company\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"name\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"templateId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"isActive\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"archivedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"companyEntity\",\"kind\":\"object\",\"type\":\"Company\",\"relationName\":\"CompanyToIncidentType\"},{\"name\":\"workIncidents\",\"kind\":\"object\",\"type\":\"WorkIncident\",\"relationName\":\"IncidentTypeToWorkIncident\"}],\"dbName\":null},\"WorkIncident\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"archivedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"isArchived\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"isDeleted\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"site\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"company\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"subcontractor\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"incidentType\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"serial\",\"kind\":\"scalar\",\"type\":\"Int\"},{\"name\":\"serialNumber\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"templateInstanceId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"creationMethod\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"workflowVersion\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"workflowStatus\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"date\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"status\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"reportedBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"reportedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"siteEntity\",\"kind\":\"object\",\"type\":\"Site\",\"relationName\":\"SiteToWorkIncident\"},{\"name\":\"companyEntity\",\"kind\":\"object\",\"type\":\"Company\",\"relationName\":\"CompanyToWorkIncident\"},{\"name\":\"subcontractorEntity\",\"kind\":\"object\",\"type\":\"SubcontractorAssignment\",\"relationName\":\"SubcontractorAssignmentToWorkIncident\"},{\"name\":\"incidentTypeEntity\",\"kind\":\"object\",\"type\":\"IncidentType\",\"relationName\":\"IncidentTypeToWorkIncident\"},{\"name\":\"reportedByEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"WorkIncidentReportedBy\"}],\"dbName\":null},\"Site\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"name\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"timezone\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"ownerCompany\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"companyEntity\",\"kind\":\"object\",\"type\":\"Company\",\"relationName\":\"CompanyToSite\"},{\"name\":\"address\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"addressEntity\",\"kind\":\"object\",\"type\":\"Address\",\"relationName\":\"AddressToSite\"},{\"name\":\"inactive\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"siteSettings\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"safetyTaskRules\",\"kind\":\"scalar\",\"type\":\"Json\"},{\"name\":\"autoAttendance\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"managerAssignments\",\"kind\":\"object\",\"type\":\"ManagerAssignment\",\"relationName\":\"ManagerAssignmentToSite\"},{\"name\":\"permits\",\"kind\":\"object\",\"type\":\"Permit\",\"relationName\":\"PermitToSite\"},{\"name\":\"safetyForms\",\"kind\":\"object\",\"type\":\"SafetyForm\",\"relationName\":\"SafetyFormToSite\"},{\"name\":\"workIncidents\",\"kind\":\"object\",\"type\":\"WorkIncident\",\"relationName\":\"SiteToWorkIncident\"},{\"name\":\"safetyTasks\",\"kind\":\"object\",\"type\":\"SafetyTask\",\"relationName\":\"SafetyTaskToSite\"},{\"name\":\"subcontractorToSites\",\"kind\":\"object\",\"type\":\"SubcontractorToSite\",\"relationName\":\"SiteToSubcontractorToSite\"},{\"name\":\"employees\",\"kind\":\"object\",\"type\":\"SiteWorkActivityStatus\",\"relationName\":\"SiteToSiteWorkActivityStatus\"},{\"name\":\"permitTypeRules\",\"kind\":\"object\",\"type\":\"PermitTypeRule\",\"relationName\":\"PermitTypeRuleToSite\"},{\"name\":\"attendancesDaily\",\"kind\":\"object\",\"type\":\"AttendanceDaily\",\"relationName\":\"AttendanceDailyToSite\"}],\"dbName\":null},\"Company\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"name\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"companySettings\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"logoUrlId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"localization\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"isDemo\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"sites\",\"kind\":\"object\",\"type\":\"Site\",\"relationName\":\"CompanyToSite\"},{\"name\":\"featureConfigs\",\"kind\":\"object\",\"type\":\"CompanyFeatureConfig\",\"relationName\":\"CompanyToCompanyFeatureConfig\"},{\"name\":\"permitTypes\",\"kind\":\"object\",\"type\":\"PermitType\",\"relationName\":\"CompanyToPermitType\"},{\"name\":\"incidentTypes\",\"kind\":\"object\",\"type\":\"IncidentType\",\"relationName\":\"CompanyToIncidentType\"},{\"name\":\"workIncidents\",\"kind\":\"object\",\"type\":\"WorkIncident\",\"relationName\":\"CompanyToWorkIncident\"},{\"name\":\"configRevisions\",\"kind\":\"object\",\"type\":\"ConfigRevision\",\"relationName\":\"CompanyToConfigRevision\"},{\"name\":\"templateAssignments\",\"kind\":\"object\",\"type\":\"TemplateAssignment\",\"relationName\":\"CompanyToTemplateAssignment\"},{\"name\":\"safetyTaskActivities\",\"kind\":\"object\",\"type\":\"SafetyTaskActivity\",\"relationName\":\"CompanyToSafetyTaskActivity\"},{\"name\":\"users\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"CompanyToUser\"}],\"dbName\":null},\"TemplateAssignment\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"updatedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"templateId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"company\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"companyEntity\",\"kind\":\"object\",\"type\":\"Company\",\"relationName\":\"CompanyToTemplateAssignment\"},{\"name\":\"feature\",\"kind\":\"scalar\",\"type\":\"String\"}],\"dbName\":null},\"Address\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"city\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"street\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"houseNumber\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"coordinates\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"sites\",\"kind\":\"object\",\"type\":\"Site\",\"relationName\":\"AddressToSite\"}],\"dbName\":null},\"SubcontractorAssignment\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"name\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"professions\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"permits\",\"kind\":\"object\",\"type\":\"Permit\",\"relationName\":\"PermitToSubcontractorAssignment\"},{\"name\":\"safetyForms\",\"kind\":\"object\",\"type\":\"SafetyForm\",\"relationName\":\"SafetyFormToSubcontractorAssignment\"},{\"name\":\"workIncidents\",\"kind\":\"object\",\"type\":\"WorkIncident\",\"relationName\":\"SubcontractorAssignmentToWorkIncident\"},{\"name\":\"safetyTasks\",\"kind\":\"object\",\"type\":\"SafetyTask\",\"relationName\":\"SafetyTaskToSubcontractorAssignment\"},{\"name\":\"subcontractorToSites\",\"kind\":\"object\",\"type\":\"SubcontractorToSite\",\"relationName\":\"SubcontractorAssignmentToSubcontractorToSite\"},{\"name\":\"permitTypeRules\",\"kind\":\"object\",\"type\":\"PermitTypeRule\",\"relationName\":\"PermitTypeRuleToSubcontractorAssignment\"},{\"name\":\"users\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"SubcontractorAssignmentToUser\"},{\"name\":\"managerAssignments\",\"kind\":\"object\",\"type\":\"ManagerAssignment\",\"relationName\":\"ManagerAssignmentToSubcontractorAssignment\"}],\"dbName\":null},\"SubcontractorToSite\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"lastPresenceDate\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"site\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"siteEntity\",\"kind\":\"object\",\"type\":\"Site\",\"relationName\":\"SiteToSubcontractorToSite\"},{\"name\":\"subcontractor\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"subcontractorEntity\",\"kind\":\"object\",\"type\":\"SubcontractorAssignment\",\"relationName\":\"SubcontractorAssignmentToSubcontractorToSite\"}],\"dbName\":null},\"RiskParameterScore\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"entityId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"entityType\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"parameter\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"relatedDate\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"explanationData\",\"kind\":\"scalar\",\"type\":\"Json\"}],\"dbName\":null},\"CompanyFeatureConfig\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"companyId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"company\",\"kind\":\"object\",\"type\":\"Company\",\"relationName\":\"CompanyToCompanyFeatureConfig\"},{\"name\":\"featureName\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"configRevision\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"configRevisionEntity\",\"kind\":\"object\",\"type\":\"ConfigRevision\",\"relationName\":\"CompanyFeatureConfigToConfigRevision\"}],\"dbName\":null},\"EntityHistory\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"entityId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"entityName\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"action\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"oldState\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"newState\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"extraData\",\"kind\":\"scalar\",\"type\":\"Json\"},{\"name\":\"userId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"companyId\",\"kind\":\"scalar\",\"type\":\"String\"}],\"dbName\":null},\"EntityRole\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"isDeleted\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"entityId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"entityType\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"roleName\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"userId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"user\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"EntityRoleToUser\"}],\"dbName\":null},\"EntityLink\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"createdAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"createdBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"deletedAt\",\"kind\":\"scalar\",\"type\":\"DateTime\"},{\"name\":\"deletedBy\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"entityAType\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"entityAId\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"entityBType\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"entityBId\",\"kind\":\"scalar\",\"type\":\"String\"}],\"dbName\":null},\"ManagerAssignment\":{\"fields\":[{\"name\":\"id\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"manager\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"site\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"managerEntity\",\"kind\":\"object\",\"type\":\"User\",\"relationName\":\"ManagerAssignmentToUser\"},{\"name\":\"siteEntity\",\"kind\":\"object\",\"type\":\"Site\",\"relationName\":\"ManagerAssignmentToSite\"},{\"name\":\"subcontractor\",\"kind\":\"scalar\",\"type\":\"String\"},{\"name\":\"subcontractorEntity\",\"kind\":\"object\",\"type\":\"SubcontractorAssignment\",\"relationName\":\"ManagerAssignmentToSubcontractorAssignment\"},{\"name\":\"active\",\"kind\":\"scalar\",\"type\":\"Boolean\"},{\"name\":\"jobTitle\",\"kind\":\"scalar\",\"type\":\"String\"}],\"dbName\":null}},\"enums\":{},\"types\":{}}")
 config.engineWasm = undefined
 
 async function decodeBase64AsWasm(wasmBase64: string): Promise<WebAssembly.Module> {
@@ -312,6 +312,26 @@ export interface PrismaClient<
     */
   get siteWorkActivityStatus(): Prisma.SiteWorkActivityStatusDelegate<ExtArgs, { omit: OmitOpts }>;
 
+  /**
+   * `prisma.attendanceDaily`: Exposes CRUD operations for the **AttendanceDaily** model.
+    * Example usage:
+    * ```ts
+    * // Fetch zero or more AttendanceDailies
+    * const attendanceDailies = await prisma.attendanceDaily.findMany()
+    * ```
+    */
+  get attendanceDaily(): Prisma.AttendanceDailyDelegate<ExtArgs, { omit: OmitOpts }>;
+
+  /**
+   * `prisma.attendanceStatus`: Exposes CRUD operations for the **AttendanceStatus** model.
+    * Example usage:
+    * ```ts
+    * // Fetch zero or more AttendanceStatuses
+    * const attendanceStatuses = await prisma.attendanceStatus.findMany()
+    * ```
+    */
+  get attendanceStatus(): Prisma.AttendanceStatusDelegate<ExtArgs, { omit: OmitOpts }>;
+
   /**
    * `prisma.profession`: Exposes CRUD operations for the **Profession** model.
     * Example usage:
````

</details>

<details>
<summary><code>nest-server/apps/safety-tasks/src/shared/infrastructure/prisma/generated/internal/prismaNamespace.ts</code> · modified · +187 −4 · generated</summary>

```diff
@@ -400,6 +400,8 @@ export const ModelName = {
   SafetyTaskParticipant: 'SafetyTaskParticipant',
   Employee: 'Employee',
   SiteWorkActivityStatus: 'SiteWorkActivityStatus',
+  AttendanceDaily: 'AttendanceDaily',
+  AttendanceStatus: 'AttendanceStatus',
   Profession: 'Profession',
   SafetyTaskContentSummary: 'SafetyTaskContentSummary',
   Recording: 'Recording',
@@ -445,7 +447,7 @@ export type TypeMap<ExtArgs extends runtime.Types.Extensions.InternalArgs = runt
     omit: GlobalOmitOptions
   }
   meta: {
-    modelProps: "safetyTaskMeeting" | "safetyTaskMeetingParticipant" | "safetyTaskActivity" | "safetyTaskActivityTemplate" | "user" | "safetyTask" | "safetyTask_attachments" | "templateInstance" | "templateRevision" | "safetyTaskParticipant" | "employee" | "siteWorkActivityStatus" | "profession" | "safetyTaskContentSummary" | "recording" | "safetyTaskMeetingScore" | "safetyTaskMeetingCoachResult" | "safetyTaskMeetingAnalysis" | "aiJobResult" | "safetyTasksInsight" | "permitType" | "permitTypePreset" | "permitTypeRule" | "configRevision" | "permit" | "pushToken" | "safetyFormType" | "safetyForm" | "incidentType" | "workIncident" | "site" | "company" | "templateAssignment" | "address" | "subcontractorAssignment" | "subcontractorToSite" | "riskParameterScore" | "companyFeatureConfig" | "entityHistory" | "entityRole" | "entityLink" | "managerAssignment"
+    modelProps: "safetyTaskMeeting" | "safetyTaskMeetingParticipant" | "safetyTaskActivity" | "safetyTaskActivityTemplate" | "user" | "safetyTask" | "safetyTask_attachments" | "safetyTaskParticipant" | "employee" | "siteWorkActivityStatus" | "attendanceDaily" | "attendanceStatus" | "profession" | "safetyTaskContentSummary" | "recording" | "safetyTaskMeetingScore" | "safetyTaskMeetingCoachResult" | "safetyTaskMeetingAnalysis" | "aiJobResult" | "safetyTasksInsight" | "permitType" | "permitTypePreset" | "permitTypeRule" | "configRevision" | "permit" | "pushToken" | "safetyFormType" | "safetyForm" | "incidentType" | "workIncident" | "site" | "company" | "templateAssignment" | "address" | "subcontractorAssignment" | "subcontractorToSite" | "riskParameterScore" | "companyFeatureConfig" | "entityHistory" | "entityRole" | "entityLink" | "managerAssignment"
     txIsolationLevel: TransactionIsolationLevel
   }
   model: {
@@ -1109,6 +1111,138 @@ export type TypeMap<ExtArgs extends runtime.Types.Extensions.InternalArgs = runt
         }
       }
     }
+    AttendanceDaily: {
+      payload: Prisma.$AttendanceDailyPayload<ExtArgs>
+      fields: Prisma.AttendanceDailyFieldRefs
+      operations: {
+        findUnique: {
+          args: Prisma.AttendanceDailyFindUniqueArgs<ExtArgs>
+          result: runtime.Types.Utils.PayloadToResult<Prisma.$AttendanceDailyPayload> | null
+        }
+        findUniqueOrThrow: {
+          args: Prisma.AttendanceDailyFindUniqueOrThrowArgs<ExtArgs>
+          result: runtime.Types.Utils.PayloadToResult<Prisma.$AttendanceDailyPayload>
+        }
+        findFirst: {
+          args: Prisma.AttendanceDailyFindFirstArgs<ExtArgs>
+          result: runtime.Types.Utils.PayloadToResult<Prisma.$AttendanceDailyPayload> | null
+        }
+        findFirstOrThrow: {
+          args: Prisma.AttendanceDailyFindFirstOrThrowArgs<ExtArgs>
+          result: runtime.Types.Utils.PayloadToResult<Prisma.$AttendanceDailyPayload>
+        }
+        findMany: {
+          args: Prisma.AttendanceDailyFindManyArgs<ExtArgs>
+          result: runtime.Types.Utils.PayloadToResult<Prisma.$AttendanceDailyPayload>[]
+        }
+        create: {
+          args: Prisma.AttendanceDailyCreateArgs<ExtArgs>
+          result: runtime.Types.Utils.PayloadToResult<Prisma.$AttendanceDailyPayload>
+        }
+        createMany: {
+          args: Prisma.AttendanceDailyCreateManyArgs<ExtArgs>
+          result: BatchPayload
+        }
+        delete: {
+          args: Prisma.AttendanceDailyDeleteArgs<ExtArgs>
+          result: runtime.Types.Utils.PayloadToResult<Prisma.$AttendanceDailyPayload>
+        }
+        update: {
+          args: Prisma.AttendanceDailyUpdateArgs<ExtArgs>
+          result: runtime.Types.Utils.PayloadToResult<Prisma.$AttendanceDailyPayload>
+        }
+        deleteMany: {
+          args: Prisma.AttendanceDailyDeleteManyArgs<ExtArgs>
+          result: BatchPayload
+        }
+        updateMany: {
+          args: Prisma.AttendanceDailyUpdateManyArgs<ExtArgs>
+          result: BatchPayload
+        }
+        upsert: {
+          args: Prisma.AttendanceDailyUpsertArgs<ExtArgs>
+          result: runtime.Types.Utils.PayloadToResult<Prisma.$AttendanceDailyPayload>
+        }
+        aggregate: {
+          args: Prisma.AttendanceDailyAggregateArgs<ExtArgs>
+          result: runtime.Types.Utils.Optional<Prisma.AggregateAttendanceDaily>
+        }
+        groupBy: {
+          args: Prisma.AttendanceDailyGroupByArgs<ExtArgs>
+          result: runtime.Types.Utils.Optional<Prisma.AttendanceDailyGroupByOutputType>[]
+        }
+        count: {
+          args: Prisma.AttendanceDailyCountArgs<ExtArgs>
+          result: runtime.Types.Utils.Optional<Prisma.AttendanceDailyCountAggregateOutputType> | number
+        }
+      }
+    }
+    AttendanceStatus: {
+      payload: Prisma.$AttendanceStatusPayload<ExtArgs>
+      fields: Prisma.AttendanceStatusFieldRefs
+      operations: {
+        findUnique: {
+          args: Prisma.AttendanceStatusFindUniqueArgs<ExtArgs>
+          result: runtime.Types.Utils.PayloadToResult<Prisma.$AttendanceStatusPayload> | null
+        }
+        findUniqueOrThrow: {
+          args: Prisma.AttendanceStatusFindUniqueOrThrowArgs<ExtArgs>
+          result: runtime.Types.Utils.PayloadToResult<Prisma.$AttendanceStatusPayload>
+        }
+        findFirst: {
+          args: Prisma.AttendanceStatusFindFirstArgs<ExtArgs>
+          result: runtime.Types.Utils.PayloadToResult<Prisma.$AttendanceStatusPayload> | null
+        }
+        findFirstOrThrow: {
+          args: Prisma.AttendanceStatusFindFirstOrThrowArgs<ExtArgs>
+          result: runtime.Types.Utils.PayloadToResult<Prisma.$AttendanceStatusPayload>
+        }
+        findMany: {
+          args: Prisma.AttendanceStatusFindManyArgs<ExtArgs>
+          result: runtime.Types.Utils.PayloadToResult<Prisma.$AttendanceStatusPayload>[]
+        }
+        create: {
+          args: Prisma.AttendanceStatusCreateArgs<ExtArgs>
+          result: runtime.Types.Utils.PayloadToResult<Prisma.$AttendanceStatusPayload>
+        }
+        createMany: {
+          args: Prisma.AttendanceStatusCreateManyArgs<ExtArgs>
+          result: BatchPayload
+        }
+        delete: {
+          args: Prisma.AttendanceStatusDeleteArgs<ExtArgs>
+          result: runtime.Types.Utils.PayloadToResult<Prisma.$AttendanceStatusPayload>
+        }
+        update: {
+          args: Prisma.AttendanceStatusUpdateArgs<ExtArgs>
+          result: runtime.Types.Utils.PayloadToResult<Prisma.$AttendanceStatusPayload>
+        }
+        deleteMany: {
+          args: Prisma.AttendanceStatusDeleteManyArgs<ExtArgs>
+          result: BatchPayload
+        }
+        updateMany: {
+          args: Prisma.AttendanceStatusUpdateManyArgs<ExtArgs>
+          result: BatchPayload
+        }
+        upsert: {
+          args: Prisma.AttendanceStatusUpsertArgs<ExtArgs>
+          result: runtime.Types.Utils.PayloadToResult<Prisma.$AttendanceStatusPayload>
+        }
+        aggregate: {
+          args: Prisma.AttendanceStatusAggregateArgs<ExtArgs>
+          result: runtime.Types.Utils.Optional<Prisma.AggregateAttendanceStatus>
+        }
+        groupBy: {
+          args: Prisma.AttendanceStatusGroupByArgs<ExtArgs>
+          result: runtime.Types.Utils.Optional<Prisma.AttendanceStatusGroupByOutputType>[]
+        }
+        count: {
+          args: Prisma.AttendanceStatusCountArgs<ExtArgs>
+          result: runtime.Types.Utils.Optional<Prisma.AttendanceStatusCountAggregateOutputType> | number
+        }
+      }
+    }
     Profession: {
       payload: Prisma.$ProfessionPayload<ExtArgs>
       fields: Prisma.ProfessionFieldRefs
@@ -3269,12 +3403,36 @@ export const SiteWorkActivityStatusScalarFieldEnum = {
   id: 'id',
   site: 'site',
   employee: 'employee',
-  stickerNumber: 'stickerNumber'
+  stickerNumber: 'stickerNumber',
+  subcontractorId: 'subcontractorId',
+  C_presentOnSite: 'C_presentOnSite'
 } as const
 
 export type SiteWorkActivityStatusScalarFieldEnum = (typeof SiteWorkActivityStatusScalarFieldEnum)[keyof typeof SiteWorkActivityStatusScalarFieldEnum]
 
 
+export const AttendanceDailyScalarFieldEnum = {
+  id: 'id',
+  site: 'site',
+  siteWorkActivityStatus: 'siteWorkActivityStatus',
+  day: 'day',
+  firstStartTime: 'firstStartTime'
+} as const
+
+export type AttendanceDailyScalarFieldEnum = (typeof AttendanceDailyScalarFieldEnum)[keyof typeof AttendanceDailyScalarFieldEnum]
+
+
+export const AttendanceStatusScalarFieldEnum = {
+  id: 'id',
+  reportDate: 'reportDate',
+  siteWorkActivityStatus: 'siteWorkActivityStatus',
+  status: 'status',
+  reportedBySystemReason: 'reportedBySystemReason'
+} as const
+
+export type AttendanceStatusScalarFieldEnum = (typeof AttendanceStatusScalarFieldEnum)[keyof typeof AttendanceStatusScalarFieldEnum]
+
+
 export const ProfessionScalarFieldEnum = {
   id: 'id',
   name: 'name',
@@ -3563,7 +3721,8 @@ export const SiteScalarFieldEnum = {
   address: 'address',
   inactive: 'inactive',
   siteSettings: 'siteSettings',
-  safetyTaskRules: 'safetyTaskRules'
+  safetyTaskRules: 'safetyTaskRules',
+  autoAttendance: 'autoAttendance'
 } as const
 
 export type SiteScalarFieldEnum = (typeof SiteScalarFieldEnum)[keyof typeof SiteScalarFieldEnum]
@@ -3864,12 +4023,34 @@ export const SiteWorkActivityStatusOrderByRelevanceFieldEnum = {
   id: 'id',
   site: 'site',
   employee: 'employee',
-  stickerNumber: 'stickerNumber'
+  stickerNumber: 'stickerNumber',
+  subcontractorId: 'subcontractorId'
 } as const
 
 export type SiteWorkActivityStatusOrderByRelevanceFieldEnum = (typeof SiteWorkActivityStatusOrderByRelevanceFieldEnum)[keyof typeof SiteWorkActivityStatusOrderByRelevanceFieldEnum]
 
 
+export const AttendanceDailyOrderByRelevanceFieldEnum = {
+  id: 'id',
+  site: 'site',
+  siteWorkActivityStatus: 'siteWorkActivityStatus',
+  day: 'day',
+  firstStartTime: 'firstStartTime'
+} as const
+
+export type AttendanceDailyOrderByRelevanceFieldEnum = (typeof AttendanceDailyOrderByRelevanceFieldEnum)[keyof typeof AttendanceDailyOrderByRelevanceFieldEnum]
+
+
+export const AttendanceStatusOrderByRelevanceFieldEnum = {
+  id: 'id',
+  siteWorkActivityStatus: 'siteWorkActivityStatus',
+  status: 'status',
+  reportedBySystemReason: 'reportedBySystemReason'
+} as const
+
+export type AttendanceStatusOrderByRelevanceFieldEnum = (typeof AttendanceStatusOrderByRelevanceFieldEnum)[keyof typeof AttendanceStatusOrderByRelevanceFieldEnum]
+
+
 export const ProfessionOrderByRelevanceFieldEnum = {
   id: 'id',
   name: 'name',
@@ -4388,6 +4569,8 @@ export type GlobalOmitConfig = {
   safetyTaskParticipant?: Prisma.SafetyTaskParticipantOmit
   employee?: Prisma.EmployeeOmit
   siteWorkActivityStatus?: Prisma.SiteWorkActivityStatusOmit
+  attendanceDaily?: Prisma.AttendanceDailyOmit
+  attendanceStatus?: Prisma.AttendanceStatusOmit
   profession?: Prisma.ProfessionOmit
   safetyTaskContentSummary?: Prisma.SafetyTaskContentSummaryOmit
   recording?: Prisma.RecordingOmit
```

</details>

<details>
<summary><code>nest-server/apps/safety-tasks/src/shared/infrastructure/prisma/generated/models.ts</code> · modified · +2 −0 · generated</summary>

```diff
@@ -18,6 +18,8 @@ export type * from './models/SafetyTask_attachments'
 export type * from './models/SafetyTaskParticipant'
 export type * from './models/Employee'
 export type * from './models/SiteWorkActivityStatus'
+export type * from './models/AttendanceDaily'
+export type * from './models/AttendanceStatus'
 export type * from './models/Profession'
 export type * from './models/SafetyTaskContentSummary'
 export type * from './models/Recording'
```

</details>

<details>
<summary><code>nest-server/apps/safety-tasks/src/shared/infrastructure/prisma/generated/models/AttendanceDaily.ts</code> · added · +1334 −0 · generated</summary>

```diff
@@ -0,0 +1,1334 @@
+
+/* !!! This is code generated by Prisma. Do not edit directly. !!! */
+/* eslint-disable */
+// biome-ignore-all lint: generated file
+// @ts-nocheck 
+/*
+ * This file exports the `AttendanceDaily` model and its related types.
+ *
+ * 🟢 You can import this file directly.
+ */
+import type * as runtime from "@prisma/client/runtime/client"
+import type * as $Enums from "../enums"
+import type * as Prisma from "../internal/prismaNamespace"
+
+/**
+ * Model AttendanceDaily
+ * 
+ */
+export type AttendanceDailyModel = runtime.Types.Result.DefaultSelection<Prisma.$AttendanceDailyPayload>
+
+export type AggregateAttendanceDaily = {
+  _count: AttendanceDailyCountAggregateOutputType | null
+  _min: AttendanceDailyMinAggregateOutputType | null
+  _max: AttendanceDailyMaxAggregateOutputType | null
+}
+
+export type AttendanceDailyMinAggregateOutputType = {
+  id: string | null
+  site: string | null
+  siteWorkActivityStatus: string | null
+  day: string | null
+  firstStartTime: string | null
+}
+
+export type AttendanceDailyMaxAggregateOutputType = {
+  id: string | null
+  site: string | null
+  siteWorkActivityStatus: string | null
+  day: string | null
+  firstStartTime: string | null
+}
+
+export type AttendanceDailyCountAggregateOutputType = {
+  id: number
+  site: number
+  siteWorkActivityStatus: number
+  day: number
+  firstStartTime: number
+  _all: number
+}
+
+
+export type AttendanceDailyMinAggregateInputType = {
+  id?: true
+  site?: true
+  siteWorkActivityStatus?: true
+  day?: true
+  firstStartTime?: true
+}
+
+export type AttendanceDailyMaxAggregateInputType = {
+  id?: true
+  site?: true
+  siteWorkActivityStatus?: true
+  day?: true
+  firstStartTime?: true
+}
+
+export type AttendanceDailyCountAggregateInputType = {
+  id?: true
+  site?: true
+  siteWorkActivityStatus?: true
+  day?: true
+  firstStartTime?: true
+  _all?: true
+}
+
+export type AttendanceDailyAggregateArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Filter which AttendanceDaily to aggregate.
+   */
+  where?: Prisma.AttendanceDailyWhereInput
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/sorting Sorting Docs}
+   * 
+   * Determine the order of AttendanceDailies to fetch.
+   */
+  orderBy?: Prisma.AttendanceDailyOrderByWithRelationInput | Prisma.AttendanceDailyOrderByWithRelationInput[]
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/pagination#cursor-based-pagination Cursor Docs}
+   * 
+   * Sets the start position
+   */
+  cursor?: Prisma.AttendanceDailyWhereUniqueInput
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/pagination Pagination Docs}
+   * 
+   * Take `±n` AttendanceDailies from the position of the cursor.
+   */
+  take?: number
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/pagination Pagination Docs}
+   * 
+   * Skip the first `n` AttendanceDailies.
+   */
+  skip?: number
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/aggregations Aggregation Docs}
+   * 
+   * Count returned AttendanceDailies
+  **/
+  _count?: true | AttendanceDailyCountAggregateInputType
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/aggregations Aggregation Docs}
+   * 
+   * Select which fields to find the minimum value
+  **/
+  _min?: AttendanceDailyMinAggregateInputType
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/aggregations Aggregation Docs}
+   * 
+   * Select which fields to find the maximum value
+  **/
+  _max?: AttendanceDailyMaxAggregateInputType
+}
+
+export type GetAttendanceDailyAggregateType<T extends AttendanceDailyAggregateArgs> = {
+      [P in keyof T & keyof AggregateAttendanceDaily]: P extends '_count' | 'count'
+    ? T[P] extends true
+      ? number
+      : Prisma.GetScalarType<T[P], AggregateAttendanceDaily[P]>
+    : Prisma.GetScalarType<T[P], AggregateAttendanceDaily[P]>
+}
+
+
+
+
+export type AttendanceDailyGroupByArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  where?: Prisma.AttendanceDailyWhereInput
+  orderBy?: Prisma.AttendanceDailyOrderByWithAggregationInput | Prisma.AttendanceDailyOrderByWithAggregationInput[]
+  by: Prisma.AttendanceDailyScalarFieldEnum[] | Prisma.AttendanceDailyScalarFieldEnum
+  having?: Prisma.AttendanceDailyScalarWhereWithAggregatesInput
+  take?: number
+  skip?: number
+  _count?: AttendanceDailyCountAggregateInputType | true
+  _min?: AttendanceDailyMinAggregateInputType
+  _max?: AttendanceDailyMaxAggregateInputType
+}
+
+export type AttendanceDailyGroupByOutputType = {
+  id: string
+  site: string
+  siteWorkActivityStatus: string
+  day: string
+  firstStartTime: string | null
+  _count: AttendanceDailyCountAggregateOutputType | null
+  _min: AttendanceDailyMinAggregateOutputType | null
+  _max: AttendanceDailyMaxAggregateOutputType | null
+}
+
+type GetAttendanceDailyGroupByPayload<T extends AttendanceDailyGroupByArgs> = Prisma.PrismaPromise<
+  Array<
+    Prisma.PickEnumerable<AttendanceDailyGroupByOutputType, T['by']> &
+      {
+        [P in ((keyof T) & (keyof AttendanceDailyGroupByOutputType))]: P extends '_count'
+          ? T[P] extends boolean
+            ? number
+            : Prisma.GetScalarType<T[P], AttendanceDailyGroupByOutputType[P]>
+          : Prisma.GetScalarType<T[P], AttendanceDailyGroupByOutputType[P]>
+      }
+    >
+  >
+
+
+
+export type AttendanceDailyWhereInput = {
+  AND?: Prisma.AttendanceDailyWhereInput | Prisma.AttendanceDailyWhereInput[]
+  OR?: Prisma.AttendanceDailyWhereInput[]
+  NOT?: Prisma.AttendanceDailyWhereInput | Prisma.AttendanceDailyWhereInput[]
+  id?: Prisma.StringFilter<"AttendanceDaily"> | string
+  site?: Prisma.StringFilter<"AttendanceDaily"> | string
+  siteWorkActivityStatus?: Prisma.StringFilter<"AttendanceDaily"> | string
+  day?: Prisma.StringFilter<"AttendanceDaily"> | string
+  firstStartTime?: Prisma.StringNullableFilter<"AttendanceDaily"> | string | null
+  siteEntity?: Prisma.XOR<Prisma.SiteScalarRelationFilter, Prisma.SiteWhereInput>
+  siteWorkActivityStatusEntity?: Prisma.XOR<Prisma.SiteWorkActivityStatusScalarRelationFilter, Prisma.SiteWorkActivityStatusWhereInput>
+}
+
+export type AttendanceDailyOrderByWithRelationInput = {
+  id?: Prisma.SortOrder
+  site?: Prisma.SortOrder
+  siteWorkActivityStatus?: Prisma.SortOrder
+  day?: Prisma.SortOrder
+  firstStartTime?: Prisma.SortOrderInput | Prisma.SortOrder
+  siteEntity?: Prisma.SiteOrderByWithRelationInput
+  siteWorkActivityStatusEntity?: Prisma.SiteWorkActivityStatusOrderByWithRelationInput
+  _relevance?: Prisma.AttendanceDailyOrderByRelevanceInput
+}
+
+export type AttendanceDailyWhereUniqueInput = Prisma.AtLeast<{
+  id?: string
+  AND?: Prisma.AttendanceDailyWhereInput | Prisma.AttendanceDailyWhereInput[]
+  OR?: Prisma.AttendanceDailyWhereInput[]
+  NOT?: Prisma.AttendanceDailyWhereInput | Prisma.AttendanceDailyWhereInput[]
+  site?: Prisma.StringFilter<"AttendanceDaily"> | string
+  siteWorkActivityStatus?: Prisma.StringFilter<"AttendanceDaily"> | string
+  day?: Prisma.StringFilter<"AttendanceDaily"> | string
+  firstStartTime?: Prisma.StringNullableFilter<"AttendanceDaily"> | string | null
+  siteEntity?: Prisma.XOR<Prisma.SiteScalarRelationFilter, Prisma.SiteWhereInput>
+  siteWorkActivityStatusEntity?: Prisma.XOR<Prisma.SiteWorkActivityStatusScalarRelationFilter, Prisma.SiteWorkActivityStatusWhereInput>
+}, "id" | "id">
+
+export type AttendanceDailyOrderByWithAggregationInput = {
+  id?: Prisma.SortOrder
+  site?: Prisma.SortOrder
+  siteWorkActivityStatus?: Prisma.SortOrder
+  day?: Prisma.SortOrder
+  firstStartTime?: Prisma.SortOrderInput | Prisma.SortOrder
+  _count?: Prisma.AttendanceDailyCountOrderByAggregateInput
+  _max?: Prisma.AttendanceDailyMaxOrderByAggregateInput
+  _min?: Prisma.AttendanceDailyMinOrderByAggregateInput
+}
+
+export type AttendanceDailyScalarWhereWithAggregatesInput = {
+  AND?: Prisma.AttendanceDailyScalarWhereWithAggregatesInput | Prisma.AttendanceDailyScalarWhereWithAggregatesInput[]
+  OR?: Prisma.AttendanceDailyScalarWhereWithAggregatesInput[]
+  NOT?: Prisma.AttendanceDailyScalarWhereWithAggregatesInput | Prisma.AttendanceDailyScalarWhereWithAggregatesInput[]
+  id?: Prisma.StringWithAggregatesFilter<"AttendanceDaily"> | string
+  site?: Prisma.StringWithAggregatesFilter<"AttendanceDaily"> | string
+  siteWorkActivityStatus?: Prisma.StringWithAggregatesFilter<"AttendanceDaily"> | string
+  day?: Prisma.StringWithAggregatesFilter<"AttendanceDaily"> | string
+  firstStartTime?: Prisma.StringNullableWithAggregatesFilter<"AttendanceDaily"> | string | null
+}
+
+export type AttendanceDailyCreateInput = {
+  id: string
+  day: string
+  firstStartTime?: string | null
+  siteEntity: Prisma.SiteCreateNestedOneWithoutAttendancesDailyInput
+  siteWorkActivityStatusEntity: Prisma.SiteWorkActivityStatusCreateNestedOneWithoutAttendancesDailyInput
+}
+
+export type AttendanceDailyUncheckedCreateInput = {
+  id: string
+  site: string
+  siteWorkActivityStatus: string
+  day: string
+  firstStartTime?: string | null
+}
+
+export type AttendanceDailyUpdateInput = {
+  id?: Prisma.StringFieldUpdateOperationsInput | string
+  day?: Prisma.StringFieldUpdateOperationsInput | string
+  firstStartTime?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+  siteEntity?: Prisma.SiteUpdateOneRequiredWithoutAttendancesDailyNestedInput
+  siteWorkActivityStatusEntity?: Prisma.SiteWorkActivityStatusUpdateOneRequiredWithoutAttendancesDailyNestedInput
+}
+
+export type AttendanceDailyUncheckedUpdateInput = {
+  id?: Prisma.StringFieldUpdateOperationsInput | string
+  site?: Prisma.StringFieldUpdateOperationsInput | string
+  siteWorkActivityStatus?: Prisma.StringFieldUpdateOperationsInput | string
+  day?: Prisma.StringFieldUpdateOperationsInput | string
+  firstStartTime?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+}
+
+export type AttendanceDailyCreateManyInput = {
+  id: string
+  site: string
+  siteWorkActivityStatus: string
+  day: string
+  firstStartTime?: string | null
+}
+
+export type AttendanceDailyUpdateManyMutationInput = {
+  id?: Prisma.StringFieldUpdateOperationsInput | string
+  day?: Prisma.StringFieldUpdateOperationsInput | string
+  firstStartTime?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+}
+
+export type AttendanceDailyUncheckedUpdateManyInput = {
+  id?: Prisma.StringFieldUpdateOperationsInput | string
+  site?: Prisma.StringFieldUpdateOperationsInput | string
+  siteWorkActivityStatus?: Prisma.StringFieldUpdateOperationsInput | string
+  day?: Prisma.StringFieldUpdateOperationsInput | string
+  firstStartTime?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+}
+
+export type AttendanceDailyListRelationFilter = {
+  every?: Prisma.AttendanceDailyWhereInput
+  some?: Prisma.AttendanceDailyWhereInput
+  none?: Prisma.AttendanceDailyWhereInput
+}
+
+export type AttendanceDailyOrderByRelationAggregateInput = {
+  _count?: Prisma.SortOrder
+}
+
+export type AttendanceDailyOrderByRelevanceInput = {
+  fields: Prisma.AttendanceDailyOrderByRelevanceFieldEnum | Prisma.AttendanceDailyOrderByRelevanceFieldEnum[]
+  sort: Prisma.SortOrder
+  search: string
+}
+
+export type AttendanceDailyCountOrderByAggregateInput = {
+  id?: Prisma.SortOrder
+  site?: Prisma.SortOrder
+  siteWorkActivityStatus?: Prisma.SortOrder
+  day?: Prisma.SortOrder
+  firstStartTime?: Prisma.SortOrder
+}
+
+export type AttendanceDailyMaxOrderByAggregateInput = {
+  id?: Prisma.SortOrder
+  site?: Prisma.SortOrder
+  siteWorkActivityStatus?: Prisma.SortOrder
+  day?: Prisma.SortOrder
+  firstStartTime?: Prisma.SortOrder
+}
+
+export type AttendanceDailyMinOrderByAggregateInput = {
+  id?: Prisma.SortOrder
+  site?: Prisma.SortOrder
+  siteWorkActivityStatus?: Prisma.SortOrder
+  day?: Prisma.SortOrder
+  firstStartTime?: Prisma.SortOrder
+}
+
+export type AttendanceDailyCreateNestedManyWithoutSiteWorkActivityStatusEntityInput = {
+  create?: Prisma.XOR<Prisma.AttendanceDailyCreateWithoutSiteWorkActivityStatusEntityInput, Prisma.AttendanceDailyUncheckedCreateWithoutSiteWorkActivityStatusEntityInput> | Prisma.AttendanceDailyCreateWithoutSiteWorkActivityStatusEntityInput[] | Prisma.AttendanceDailyUncheckedCreateWithoutSiteWorkActivityStatusEntityInput[]
+  connectOrCreate?: Prisma.AttendanceDailyCreateOrConnectWithoutSiteWorkActivityStatusEntityInput | Prisma.AttendanceDailyCreateOrConnectWithoutSiteWorkActivityStatusEntityInput[]
+  createMany?: Prisma.AttendanceDailyCreateManySiteWorkActivityStatusEntityInputEnvelope
+  connect?: Prisma.AttendanceDailyWhereUniqueInput | Prisma.AttendanceDailyWhereUniqueInput[]
+}
+
+export type AttendanceDailyUncheckedCreateNestedManyWithoutSiteWorkActivityStatusEntityInput = {
+  create?: Prisma.XOR<Prisma.AttendanceDailyCreateWithoutSiteWorkActivityStatusEntityInput, Prisma.AttendanceDailyUncheckedCreateWithoutSiteWorkActivityStatusEntityInput> | Prisma.AttendanceDailyCreateWithoutSiteWorkActivityStatusEntityInput[] | Prisma.AttendanceDailyUncheckedCreateWithoutSiteWorkActivityStatusEntityInput[]
+  connectOrCreate?: Prisma.AttendanceDailyCreateOrConnectWithoutSiteWorkActivityStatusEntityInput | Prisma.AttendanceDailyCreateOrConnectWithoutSiteWorkActivityStatusEntityInput[]
+  createMany?: Prisma.AttendanceDailyCreateManySiteWorkActivityStatusEntityInputEnvelope
+  connect?: Prisma.AttendanceDailyWhereUniqueInput | Prisma.AttendanceDailyWhereUniqueInput[]
+}
+
+export type AttendanceDailyUpdateManyWithoutSiteWorkActivityStatusEntityNestedInput = {
+  create?: Prisma.XOR<Prisma.AttendanceDailyCreateWithoutSiteWorkActivityStatusEntityInput, Prisma.AttendanceDailyUncheckedCreateWithoutSiteWorkActivityStatusEntityInput> | Prisma.AttendanceDailyCreateWithoutSiteWorkActivityStatusEntityInput[] | Prisma.AttendanceDailyUncheckedCreateWithoutSiteWorkActivityStatusEntityInput[]
+  connectOrCreate?: Prisma.AttendanceDailyCreateOrConnectWithoutSiteWorkActivityStatusEntityInput | Prisma.AttendanceDailyCreateOrConnectWithoutSiteWorkActivityStatusEntityInput[]
+  upsert?: Prisma.AttendanceDailyUpsertWithWhereUniqueWithoutSiteWorkActivityStatusEntityInput | Prisma.AttendanceDailyUpsertWithWhereUniqueWithoutSiteWorkActivityStatusEntityInput[]
+  createMany?: Prisma.AttendanceDailyCreateManySiteWorkActivityStatusEntityInputEnvelope
+  set?: Prisma.AttendanceDailyWhereUniqueInput | Prisma.AttendanceDailyWhereUniqueInput[]
+  disconnect?: Prisma.AttendanceDailyWhereUniqueInput | Prisma.AttendanceDailyWhereUniqueInput[]
+  delete?: Prisma.AttendanceDailyWhereUniqueInput | Prisma.AttendanceDailyWhereUniqueInput[]
+  connect?: Prisma.AttendanceDailyWhereUniqueInput | Prisma.AttendanceDailyWhereUniqueInput[]
+  update?: Prisma.AttendanceDailyUpdateWithWhereUniqueWithoutSiteWorkActivityStatusEntityInput | Prisma.AttendanceDailyUpdateWithWhereUniqueWithoutSiteWorkActivityStatusEntityInput[]
+  updateMany?: Prisma.AttendanceDailyUpdateManyWithWhereWithoutSiteWorkActivityStatusEntityInput | Prisma.AttendanceDailyUpdateManyWithWhereWithoutSiteWorkActivityStatusEntityInput[]
+  deleteMany?: Prisma.AttendanceDailyScalarWhereInput | Prisma.AttendanceDailyScalarWhereInput[]
+}
+
+export type AttendanceDailyUncheckedUpdateManyWithoutSiteWorkActivityStatusEntityNestedInput = {
+  create?: Prisma.XOR<Prisma.AttendanceDailyCreateWithoutSiteWorkActivityStatusEntityInput, Prisma.AttendanceDailyUncheckedCreateWithoutSiteWorkActivityStatusEntityInput> | Prisma.AttendanceDailyCreateWithoutSiteWorkActivityStatusEntityInput[] | Prisma.AttendanceDailyUncheckedCreateWithoutSiteWorkActivityStatusEntityInput[]
+  connectOrCreate?: Prisma.AttendanceDailyCreateOrConnectWithoutSiteWorkActivityStatusEntityInput | Prisma.AttendanceDailyCreateOrConnectWithoutSiteWorkActivityStatusEntityInput[]
+  upsert?: Prisma.AttendanceDailyUpsertWithWhereUniqueWithoutSiteWorkActivityStatusEntityInput | Prisma.AttendanceDailyUpsertWithWhereUniqueWithoutSiteWorkActivityStatusEntityInput[]
+  createMany?: Prisma.AttendanceDailyCreateManySiteWorkActivityStatusEntityInputEnvelope
+  set?: Prisma.AttendanceDailyWhereUniqueInput | Prisma.AttendanceDailyWhereUniqueInput[]
+  disconnect?: Prisma.AttendanceDailyWhereUniqueInput | Prisma.AttendanceDailyWhereUniqueInput[]
+  delete?: Prisma.AttendanceDailyWhereUniqueInput | Prisma.AttendanceDailyWhereUniqueInput[]
+  connect?: Prisma.AttendanceDailyWhereUniqueInput | Prisma.AttendanceDailyWhereUniqueInput[]
+  update?: Prisma.AttendanceDailyUpdateWithWhereUniqueWithoutSiteWorkActivityStatusEntityInput | Prisma.AttendanceDailyUpdateWithWhereUniqueWithoutSiteWorkActivityStatusEntityInput[]
+  updateMany?: Prisma.AttendanceDailyUpdateManyWithWhereWithoutSiteWorkActivityStatusEntityInput | Prisma.AttendanceDailyUpdateManyWithWhereWithoutSiteWorkActivityStatusEntityInput[]
+  deleteMany?: Prisma.AttendanceDailyScalarWhereInput | Prisma.AttendanceDailyScalarWhereInput[]
+}
+
+export type AttendanceDailyCreateNestedManyWithoutSiteEntityInput = {
+  create?: Prisma.XOR<Prisma.AttendanceDailyCreateWithoutSiteEntityInput, Prisma.AttendanceDailyUncheckedCreateWithoutSiteEntityInput> | Prisma.AttendanceDailyCreateWithoutSiteEntityInput[] | Prisma.AttendanceDailyUncheckedCreateWithoutSiteEntityInput[]
+  connectOrCreate?: Prisma.AttendanceDailyCreateOrConnectWithoutSiteEntityInput | Prisma.AttendanceDailyCreateOrConnectWithoutSiteEntityInput[]
+  createMany?: Prisma.AttendanceDailyCreateManySiteEntityInputEnvelope
+  connect?: Prisma.AttendanceDailyWhereUniqueInput | Prisma.AttendanceDailyWhereUniqueInput[]
+}
+
+export type AttendanceDailyUncheckedCreateNestedManyWithoutSiteEntityInput = {
+  create?: Prisma.XOR<Prisma.AttendanceDailyCreateWithoutSiteEntityInput, Prisma.AttendanceDailyUncheckedCreateWithoutSiteEntityInput> | Prisma.AttendanceDailyCreateWithoutSiteEntityInput[] | Prisma.AttendanceDailyUncheckedCreateWithoutSiteEntityInput[]
+  connectOrCreate?: Prisma.AttendanceDailyCreateOrConnectWithoutSiteEntityInput | Prisma.AttendanceDailyCreateOrConnectWithoutSiteEntityInput[]
+  createMany?: Prisma.AttendanceDailyCreateManySiteEntityInputEnvelope
+  connect?: Prisma.AttendanceDailyWhereUniqueInput | Prisma.AttendanceDailyWhereUniqueInput[]
+}
+
+export type AttendanceDailyUpdateManyWithoutSiteEntityNestedInput = {
+  create?: Prisma.XOR<Prisma.AttendanceDailyCreateWithoutSiteEntityInput, Prisma.AttendanceDailyUncheckedCreateWithoutSiteEntityInput> | Prisma.AttendanceDailyCreateWithoutSiteEntityInput[] | Prisma.AttendanceDailyUncheckedCreateWithoutSiteEntityInput[]
+  connectOrCreate?: Prisma.AttendanceDailyCreateOrConnectWithoutSiteEntityInput | Prisma.AttendanceDailyCreateOrConnectWithoutSiteEntityInput[]
+  upsert?: Prisma.AttendanceDailyUpsertWithWhereUniqueWithoutSiteEntityInput | Prisma.AttendanceDailyUpsertWithWhereUniqueWithoutSiteEntityInput[]
+  createMany?: Prisma.AttendanceDailyCreateManySiteEntityInputEnvelope
+  set?: Prisma.AttendanceDailyWhereUniqueInput | Prisma.AttendanceDailyWhereUniqueInput[]
+  disconnect?: Prisma.AttendanceDailyWhereUniqueInput | Prisma.AttendanceDailyWhereUniqueInput[]
+  delete?: Prisma.AttendanceDailyWhereUniqueInput | Prisma.AttendanceDailyWhereUniqueInput[]
+  connect?: Prisma.AttendanceDailyWhereUniqueInput | Prisma.AttendanceDailyWhereUniqueInput[]
+  update?: Prisma.AttendanceDailyUpdateWithWhereUniqueWithoutSiteEntityInput | Prisma.AttendanceDailyUpdateWithWhereUniqueWithoutSiteEntityInput[]
+  updateMany?: Prisma.AttendanceDailyUpdateManyWithWhereWithoutSiteEntityInput | Prisma.AttendanceDailyUpdateManyWithWhereWithoutSiteEntityInput[]
+  deleteMany?: Prisma.AttendanceDailyScalarWhereInput | Prisma.AttendanceDailyScalarWhereInput[]
+}
+
+export type AttendanceDailyUncheckedUpdateManyWithoutSiteEntityNestedInput = {
+  create?: Prisma.XOR<Prisma.AttendanceDailyCreateWithoutSiteEntityInput, Prisma.AttendanceDailyUncheckedCreateWithoutSiteEntityInput> | Prisma.AttendanceDailyCreateWithoutSiteEntityInput[] | Prisma.AttendanceDailyUncheckedCreateWithoutSiteEntityInput[]
+  connectOrCreate?: Prisma.AttendanceDailyCreateOrConnectWithoutSiteEntityInput | Prisma.AttendanceDailyCreateOrConnectWithoutSiteEntityInput[]
+  upsert?: Prisma.AttendanceDailyUpsertWithWhereUniqueWithoutSiteEntityInput | Prisma.AttendanceDailyUpsertWithWhereUniqueWithoutSiteEntityInput[]
+  createMany?: Prisma.AttendanceDailyCreateManySiteEntityInputEnvelope
+  set?: Prisma.AttendanceDailyWhereUniqueInput | Prisma.AttendanceDailyWhereUniqueInput[]
+  disconnect?: Prisma.AttendanceDailyWhereUniqueInput | Prisma.AttendanceDailyWhereUniqueInput[]
+  delete?: Prisma.AttendanceDailyWhereUniqueInput | Prisma.AttendanceDailyWhereUniqueInput[]
+  connect?: Prisma.AttendanceDailyWhereUniqueInput | Prisma.AttendanceDailyWhereUniqueInput[]
+  update?: Prisma.AttendanceDailyUpdateWithWhereUniqueWithoutSiteEntityInput | Prisma.AttendanceDailyUpdateWithWhereUniqueWithoutSiteEntityInput[]
+  updateMany?: Prisma.AttendanceDailyUpdateManyWithWhereWithoutSiteEntityInput | Prisma.AttendanceDailyUpdateManyWithWhereWithoutSiteEntityInput[]
+  deleteMany?: Prisma.AttendanceDailyScalarWhereInput | Prisma.AttendanceDailyScalarWhereInput[]
+}
+
+export type AttendanceDailyCreateWithoutSiteWorkActivityStatusEntityInput = {
+  id: string
+  day: string
+  firstStartTime?: string | null
+  siteEntity: Prisma.SiteCreateNestedOneWithoutAttendancesDailyInput
+}
+
+export type AttendanceDailyUncheckedCreateWithoutSiteWorkActivityStatusEntityInput = {
+  id: string
+  site: string
+  day: string
+  firstStartTime?: string | null
+}
+
+export type AttendanceDailyCreateOrConnectWithoutSiteWorkActivityStatusEntityInput = {
+  where: Prisma.AttendanceDailyWhereUniqueInput
+  create: Prisma.XOR<Prisma.AttendanceDailyCreateWithoutSiteWorkActivityStatusEntityInput, Prisma.AttendanceDailyUncheckedCreateWithoutSiteWorkActivityStatusEntityInput>
+}
+
+export type AttendanceDailyCreateManySiteWorkActivityStatusEntityInputEnvelope = {
+  data: Prisma.AttendanceDailyCreateManySiteWorkActivityStatusEntityInput | Prisma.AttendanceDailyCreateManySiteWorkActivityStatusEntityInput[]
+  skipDuplicates?: boolean
+}
+
+export type AttendanceDailyUpsertWithWhereUniqueWithoutSiteWorkActivityStatusEntityInput = {
+  where: Prisma.AttendanceDailyWhereUniqueInput
+  update: Prisma.XOR<Prisma.AttendanceDailyUpdateWithoutSiteWorkActivityStatusEntityInput, Prisma.AttendanceDailyUncheckedUpdateWithoutSiteWorkActivityStatusEntityInput>
+  create: Prisma.XOR<Prisma.AttendanceDailyCreateWithoutSiteWorkActivityStatusEntityInput, Prisma.AttendanceDailyUncheckedCreateWithoutSiteWorkActivityStatusEntityInput>
+}
+
+export type AttendanceDailyUpdateWithWhereUniqueWithoutSiteWorkActivityStatusEntityInput = {
+  where: Prisma.AttendanceDailyWhereUniqueInput
+  data: Prisma.XOR<Prisma.AttendanceDailyUpdateWithoutSiteWorkActivityStatusEntityInput, Prisma.AttendanceDailyUncheckedUpdateWithoutSiteWorkActivityStatusEntityInput>
+}
+
+export type AttendanceDailyUpdateManyWithWhereWithoutSiteWorkActivityStatusEntityInput = {
+  where: Prisma.AttendanceDailyScalarWhereInput
+  data: Prisma.XOR<Prisma.AttendanceDailyUpdateManyMutationInput, Prisma.AttendanceDailyUncheckedUpdateManyWithoutSiteWorkActivityStatusEntityInput>
+}
+
+export type AttendanceDailyScalarWhereInput = {
+  AND?: Prisma.AttendanceDailyScalarWhereInput | Prisma.AttendanceDailyScalarWhereInput[]
+  OR?: Prisma.AttendanceDailyScalarWhereInput[]
+  NOT?: Prisma.AttendanceDailyScalarWhereInput | Prisma.AttendanceDailyScalarWhereInput[]
+  id?: Prisma.StringFilter<"AttendanceDaily"> | string
+  site?: Prisma.StringFilter<"AttendanceDaily"> | string
+  siteWorkActivityStatus?: Prisma.StringFilter<"AttendanceDaily"> | string
+  day?: Prisma.StringFilter<"AttendanceDaily"> | string
+  firstStartTime?: Prisma.StringNullableFilter<"AttendanceDaily"> | string | null
+}
+
+export type AttendanceDailyCreateWithoutSiteEntityInput = {
+  id: string
+  day: string
+  firstStartTime?: string | null
+  siteWorkActivityStatusEntity: Prisma.SiteWorkActivityStatusCreateNestedOneWithoutAttendancesDailyInput
+}
+
+export type AttendanceDailyUncheckedCreateWithoutSiteEntityInput = {
+  id: string
+  siteWorkActivityStatus: string
+  day: string
+  firstStartTime?: string | null
+}
+
+export type AttendanceDailyCreateOrConnectWithoutSiteEntityInput = {
+  where: Prisma.AttendanceDailyWhereUniqueInput
+  create: Prisma.XOR<Prisma.AttendanceDailyCreateWithoutSiteEntityInput, Prisma.AttendanceDailyUncheckedCreateWithoutSiteEntityInput>
+}
+
+export type AttendanceDailyCreateManySiteEntityInputEnvelope = {
+  data: Prisma.AttendanceDailyCreateManySiteEntityInput | Prisma.AttendanceDailyCreateManySiteEntityInput[]
+  skipDuplicates?: boolean
+}
+
+export type AttendanceDailyUpsertWithWhereUniqueWithoutSiteEntityInput = {
+  where: Prisma.AttendanceDailyWhereUniqueInput
+  update: Prisma.XOR<Prisma.AttendanceDailyUpdateWithoutSiteEntityInput, Prisma.AttendanceDailyUncheckedUpdateWithoutSiteEntityInput>
+  create: Prisma.XOR<Prisma.AttendanceDailyCreateWithoutSiteEntityInput, Prisma.AttendanceDailyUncheckedCreateWithoutSiteEntityInput>
+}
+
+export type AttendanceDailyUpdateWithWhereUniqueWithoutSiteEntityInput = {
+  where: Prisma.AttendanceDailyWhereUniqueInput
+  data: Prisma.XOR<Prisma.AttendanceDailyUpdateWithoutSiteEntityInput, Prisma.AttendanceDailyUncheckedUpdateWithoutSiteEntityInput>
+}
+
+export type AttendanceDailyUpdateManyWithWhereWithoutSiteEntityInput = {
+  where: Prisma.AttendanceDailyScalarWhereInput
+  data: Prisma.XOR<Prisma.AttendanceDailyUpdateManyMutationInput, Prisma.AttendanceDailyUncheckedUpdateManyWithoutSiteEntityInput>
+}
+
+export type AttendanceDailyCreateManySiteWorkActivityStatusEntityInput = {
+  id: string
+  site: string
+  day: string
+  firstStartTime?: string | null
+}
+
+export type AttendanceDailyUpdateWithoutSiteWorkActivityStatusEntityInput = {
+  id?: Prisma.StringFieldUpdateOperationsInput | string
+  day?: Prisma.StringFieldUpdateOperationsInput | string
+  firstStartTime?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+  siteEntity?: Prisma.SiteUpdateOneRequiredWithoutAttendancesDailyNestedInput
+}
+
+export type AttendanceDailyUncheckedUpdateWithoutSiteWorkActivityStatusEntityInput = {
+  id?: Prisma.StringFieldUpdateOperationsInput | string
+  site?: Prisma.StringFieldUpdateOperationsInput | string
+  day?: Prisma.StringFieldUpdateOperationsInput | string
+  firstStartTime?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+}
+
+export type AttendanceDailyUncheckedUpdateManyWithoutSiteWorkActivityStatusEntityInput = {
+  id?: Prisma.StringFieldUpdateOperationsInput | string
+  site?: Prisma.StringFieldUpdateOperationsInput | string
+  day?: Prisma.StringFieldUpdateOperationsInput | string
+  firstStartTime?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+}
+
+export type AttendanceDailyCreateManySiteEntityInput = {
+  id: string
+  siteWorkActivityStatus: string
+  day: string
+  firstStartTime?: string | null
+}
+
+export type AttendanceDailyUpdateWithoutSiteEntityInput = {
+  id?: Prisma.StringFieldUpdateOperationsInput | string
+  day?: Prisma.StringFieldUpdateOperationsInput | string
+  firstStartTime?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+  siteWorkActivityStatusEntity?: Prisma.SiteWorkActivityStatusUpdateOneRequiredWithoutAttendancesDailyNestedInput
+}
+
+export type AttendanceDailyUncheckedUpdateWithoutSiteEntityInput = {
+  id?: Prisma.StringFieldUpdateOperationsInput | string
+  siteWorkActivityStatus?: Prisma.StringFieldUpdateOperationsInput | string
+  day?: Prisma.StringFieldUpdateOperationsInput | string
+  firstStartTime?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+}
+
+export type AttendanceDailyUncheckedUpdateManyWithoutSiteEntityInput = {
+  id?: Prisma.StringFieldUpdateOperationsInput | string
+  siteWorkActivityStatus?: Prisma.StringFieldUpdateOperationsInput | string
+  day?: Prisma.StringFieldUpdateOperationsInput | string
+  firstStartTime?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+}
+
+
+
+export type AttendanceDailySelect<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = runtime.Types.Extensions.GetSelect<{
+  id?: boolean
+  site?: boolean
+  siteWorkActivityStatus?: boolean
+  day?: boolean
+  firstStartTime?: boolean
+  siteEntity?: boolean | Prisma.SiteDefaultArgs<ExtArgs>
+  siteWorkActivityStatusEntity?: boolean | Prisma.SiteWorkActivityStatusDefaultArgs<ExtArgs>
+}, ExtArgs["result"]["attendanceDaily"]>
+
+
+
+export type AttendanceDailySelectScalar = {
+  id?: boolean
+  site?: boolean
+  siteWorkActivityStatus?: boolean
+  day?: boolean
+  firstStartTime?: boolean
+}
+
+export type AttendanceDailyOmit<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = runtime.Types.Extensions.GetOmit<"id" | "site" | "siteWorkActivityStatus" | "day" | "firstStartTime", ExtArgs["result"]["attendanceDaily"]>
+export type AttendanceDailyInclude<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  siteEntity?: boolean | Prisma.SiteDefaultArgs<ExtArgs>
+  siteWorkActivityStatusEntity?: boolean | Prisma.SiteWorkActivityStatusDefaultArgs<ExtArgs>
+}
+
+export type $AttendanceDailyPayload<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  name: "AttendanceDaily"
+  objects: {
+    siteEntity: Prisma.$SitePayload<ExtArgs>
+    siteWorkActivityStatusEntity: Prisma.$SiteWorkActivityStatusPayload<ExtArgs>
+  }
+  scalars: runtime.Types.Extensions.GetPayloadResult<{
+    id: string
+    site: string
+    siteWorkActivityStatus: string
+    day: string
+    firstStartTime: string | null
+  }, ExtArgs["result"]["attendanceDaily"]>
+  composites: {}
+}
+
+export type AttendanceDailyGetPayload<S extends boolean | null | undefined | AttendanceDailyDefaultArgs> = runtime.Types.Result.GetResult<Prisma.$AttendanceDailyPayload, S>
+
+export type AttendanceDailyCountArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> =
+  Omit<AttendanceDailyFindManyArgs, 'select' | 'include' | 'distinct' | 'omit'> & {
+    select?: AttendanceDailyCountAggregateInputType | true
+  }
+
+export interface AttendanceDailyDelegate<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs, GlobalOmitOptions = {}> {
+  [K: symbol]: { types: Prisma.TypeMap<ExtArgs>['model']['AttendanceDaily'], meta: { name: 'AttendanceDaily' } }
+  /**
+   * Find zero or one AttendanceDaily that matches the filter.
+   * @param {AttendanceDailyFindUniqueArgs} args - Arguments to find a AttendanceDaily
+   * @example
+   * // Get one AttendanceDaily
+   * const attendanceDaily = await prisma.attendanceDaily.findUnique({
+   *   where: {
+   *     // ... provide filter here
+   *   }
+   * })
+   */
+  findUnique<T extends AttendanceDailyFindUniqueArgs>(args: Prisma.SelectSubset<T, AttendanceDailyFindUniqueArgs<ExtArgs>>): Prisma.Prisma__AttendanceDailyClient<runtime.Types.Result.GetResult<Prisma.$AttendanceDailyPayload<ExtArgs>, T, "findUnique", GlobalOmitOptions> | null, null, ExtArgs, GlobalOmitOptions>
+
+  /**
+   * Find one AttendanceDaily that matches the filter or throw an error with `error.code='P2025'`
+   * if no matches were found.
+   * @param {AttendanceDailyFindUniqueOrThrowArgs} args - Arguments to find a AttendanceDaily
+   * @example
+   * // Get one AttendanceDaily
+   * const attendanceDaily = await prisma.attendanceDaily.findUniqueOrThrow({
+   *   where: {
+   *     // ... provide filter here
+   *   }
+   * })
+   */
+  findUniqueOrThrow<T extends AttendanceDailyFindUniqueOrThrowArgs>(args: Prisma.SelectSubset<T, AttendanceDailyFindUniqueOrThrowArgs<ExtArgs>>): Prisma.Prisma__AttendanceDailyClient<runtime.Types.Result.GetResult<Prisma.$AttendanceDailyPayload<ExtArgs>, T, "findUniqueOrThrow", GlobalOmitOptions>, never, ExtArgs, GlobalOmitOptions>
+
+  /**
+   * Find the first AttendanceDaily that matches the filter.
+   * Note, that providing `undefined` is treated as the value not being there.
+   * Read more here: https://pris.ly/d/null-undefined
+   * @param {AttendanceDailyFindFirstArgs} args - Arguments to find a AttendanceDaily
+   * @example
+   * // Get one AttendanceDaily
+   * const attendanceDaily = await prisma.attendanceDaily.findFirst({
+   *   where: {
+   *     // ... provide filter here
+   *   }
+   * })
+   */
+  findFirst<T extends AttendanceDailyFindFirstArgs>(args?: Prisma.SelectSubset<T, AttendanceDailyFindFirstArgs<ExtArgs>>): Prisma.Prisma__AttendanceDailyClient<runtime.Types.Result.GetResult<Prisma.$AttendanceDailyPayload<ExtArgs>, T, "findFirst", GlobalOmitOptions> | null, null, ExtArgs, GlobalOmitOptions>
+
+  /**
+   * Find the first AttendanceDaily that matches the filter or
+   * throw `PrismaKnownClientError` with `P2025` code if no matches were found.
+   * Note, that providing `undefined` is treated as the value not being there.
+   * Read more here: https://pris.ly/d/null-undefined
+   * @param {AttendanceDailyFindFirstOrThrowArgs} args - Arguments to find a AttendanceDaily
+   * @example
+   * // Get one AttendanceDaily
+   * const attendanceDaily = await prisma.attendanceDaily.findFirstOrThrow({
+   *   where: {
+   *     // ... provide filter here
+   *   }
+   * })
+   */
+  findFirstOrThrow<T extends AttendanceDailyFindFirstOrThrowArgs>(args?: Prisma.SelectSubset<T, AttendanceDailyFindFirstOrThrowArgs<ExtArgs>>): Prisma.Prisma__AttendanceDailyClient<runtime.Types.Result.GetResult<Prisma.$AttendanceDailyPayload<ExtArgs>, T, "findFirstOrThrow", GlobalOmitOptions>, never, ExtArgs, GlobalOmitOptions>
+
+  /**
+   * Find zero or more AttendanceDailies that matches the filter.
+   * Note, that providing `undefined` is treated as the value not being there.
+   * Read more here: https://pris.ly/d/null-undefined
+   * @param {AttendanceDailyFindManyArgs} args - Arguments to filter and select certain fields only.
+   * @example
+   * // Get all AttendanceDailies
+   * const attendanceDailies = await prisma.attendanceDaily.findMany()
+   * 
+   * // Get first 10 AttendanceDailies
+   * const attendanceDailies = await prisma.attendanceDaily.findMany({ take: 10 })
+   * 
+   * // Only select the `id`
+   * const attendanceDailyWithIdOnly = await prisma.attendanceDaily.findMany({ select: { id: true } })
+   * 
+   */
+  findMany<T extends AttendanceDailyFindManyArgs>(args?: Prisma.SelectSubset<T, AttendanceDailyFindManyArgs<ExtArgs>>): Prisma.PrismaPromise<runtime.Types.Result.GetResult<Prisma.$AttendanceDailyPayload<ExtArgs>, T, "findMany", GlobalOmitOptions>>
+
+  /**
+   * Create a AttendanceDaily.
+   * @param {AttendanceDailyCreateArgs} args - Arguments to create a AttendanceDaily.
+   * @example
+   * // Create one AttendanceDaily
+   * const AttendanceDaily = await prisma.attendanceDaily.create({
+   *   data: {
+   *     // ... data to create a AttendanceDaily
+   *   }
+   * })
+   * 
+   */
+  create<T extends AttendanceDailyCreateArgs>(args: Prisma.SelectSubset<T, AttendanceDailyCreateArgs<ExtArgs>>): Prisma.Prisma__AttendanceDailyClient<runtime.Types.Result.GetResult<Prisma.$AttendanceDailyPayload<ExtArgs>, T, "create", GlobalOmitOptions>, never, ExtArgs, GlobalOmitOptions>
+
+  /**
+   * Create many AttendanceDailies.
+   * @param {AttendanceDailyCreateManyArgs} args - Arguments to create many AttendanceDailies.
+   * @example
+   * // Create many AttendanceDailies
+   * const attendanceDaily = await prisma.attendanceDaily.createMany({
+   *   data: [
+   *     // ... provide data here
+   *   ]
+   * })
+   *     
+   */
+  createMany<T extends AttendanceDailyCreateManyArgs>(args?: Prisma.SelectSubset<T, AttendanceDailyCreateManyArgs<ExtArgs>>): Prisma.PrismaPromise<Prisma.BatchPayload>
+
+  /**
+   * Delete a AttendanceDaily.
+   * @param {AttendanceDailyDeleteArgs} args - Arguments to delete one AttendanceDaily.
+   * @example
+   * // Delete one AttendanceDaily
+   * const AttendanceDaily = await prisma.attendanceDaily.delete({
+   *   where: {
+   *     // ... filter to delete one AttendanceDaily
+   *   }
+   * })
+   * 
+   */
+  delete<T extends AttendanceDailyDeleteArgs>(args: Prisma.SelectSubset<T, AttendanceDailyDeleteArgs<ExtArgs>>): Prisma.Prisma__AttendanceDailyClient<runtime.Types.Result.GetResult<Prisma.$AttendanceDailyPayload<ExtArgs>, T, "delete", GlobalOmitOptions>, never, ExtArgs, GlobalOmitOptions>
+
+  /**
+   * Update one AttendanceDaily.
+   * @param {AttendanceDailyUpdateArgs} args - Arguments to update one AttendanceDaily.
+   * @example
+   * // Update one AttendanceDaily
+   * const attendanceDaily = await prisma.attendanceDaily.update({
+   *   where: {
+   *     // ... provide filter here
+   *   },
+   *   data: {
+   *     // ... provide data here
+   *   }
+   * })
+   * 
+   */
+  update<T extends AttendanceDailyUpdateArgs>(args: Prisma.SelectSubset<T, AttendanceDailyUpdateArgs<ExtArgs>>): Prisma.Prisma__AttendanceDailyClient<runtime.Types.Result.GetResult<Prisma.$AttendanceDailyPayload<ExtArgs>, T, "update", GlobalOmitOptions>, never, ExtArgs, GlobalOmitOptions>
+
+  /**
+   * Delete zero or more AttendanceDailies.
+   * @param {AttendanceDailyDeleteManyArgs} args - Arguments to filter AttendanceDailies to delete.
+   * @example
+   * // Delete a few AttendanceDailies
+   * const { count } = await prisma.attendanceDaily.deleteMany({
+   *   where: {
+   *     // ... provide filter here
+   *   }
+   * })
+   * 
+   */
+  deleteMany<T extends AttendanceDailyDeleteManyArgs>(args?: Prisma.SelectSubset<T, AttendanceDailyDeleteManyArgs<ExtArgs>>): Prisma.PrismaPromise<Prisma.BatchPayload>
+
+  /**
+   * Update zero or more AttendanceDailies.
+   * Note, that providing `undefined` is treated as the value not being there.
+   * Read more here: https://pris.ly/d/null-undefined
+   * @param {AttendanceDailyUpdateManyArgs} args - Arguments to update one or more rows.
+   * @example
+   * // Update many AttendanceDailies
+   * const attendanceDaily = await prisma.attendanceDaily.updateMany({
+   *   where: {
+   *     // ... provide filter here
+   *   },
+   *   data: {
+   *     // ... provide data here
+   *   }
+   * })
+   * 
+   */
+  updateMany<T extends AttendanceDailyUpdateManyArgs>(args: Prisma.SelectSubset<T, AttendanceDailyUpdateManyArgs<ExtArgs>>): Prisma.PrismaPromise<Prisma.BatchPayload>
+
+  /**
+   * Create or update one AttendanceDaily.
+   * @param {AttendanceDailyUpsertArgs} args - Arguments to update or create a AttendanceDaily.
+   * @example
+   * // Update or create a AttendanceDaily
+   * const attendanceDaily = await prisma.attendanceDaily.upsert({
+   *   create: {
+   *     // ... data to create a AttendanceDaily
+   *   },
+   *   update: {
+   *     // ... in case it already exists, update
+   *   },
+   *   where: {
+   *     // ... the filter for the AttendanceDaily we want to update
+   *   }
+   * })
+   */
+  upsert<T extends AttendanceDailyUpsertArgs>(args: Prisma.SelectSubset<T, AttendanceDailyUpsertArgs<ExtArgs>>): Prisma.Prisma__AttendanceDailyClient<runtime.Types.Result.GetResult<Prisma.$AttendanceDailyPayload<ExtArgs>, T, "upsert", GlobalOmitOptions>, never, ExtArgs, GlobalOmitOptions>
+
+
+  /**
+   * Count the number of AttendanceDailies.
+   * Note, that providing `undefined` is treated as the value not being there.
+   * Read more here: https://pris.ly/d/null-undefined
+   * @param {AttendanceDailyCountArgs} args - Arguments to filter AttendanceDailies to count.
+   * @example
+   * // Count the number of AttendanceDailies
+   * const count = await prisma.attendanceDaily.count({
+   *   where: {
+   *     // ... the filter for the AttendanceDailies we want to count
+   *   }
+   * })
+  **/
+  count<T extends AttendanceDailyCountArgs>(
+    args?: Prisma.Subset<T, AttendanceDailyCountArgs>,
+  ): Prisma.PrismaPromise<
+    T extends runtime.Types.Utils.Record<'select', any>
+      ? T['select'] extends true
+        ? number
+        : Prisma.GetScalarType<T['select'], AttendanceDailyCountAggregateOutputType>
+      : number
+  >
+
+  /**
+   * Allows you to perform aggregations operations on a AttendanceDaily.
+   * Note, that providing `undefined` is treated as the value not being there.
+   * Read more here: https://pris.ly/d/null-undefined
+   * @param {AttendanceDailyAggregateArgs} args - Select which aggregations you would like to apply and on what fields.
+   * @example
+   * // Ordered by age ascending
+   * // Where email contains prisma.io
+   * // Limited to the 10 users
+   * const aggregations = await prisma.user.aggregate({
+   *   _avg: {
+   *     age: true,
+   *   },
+   *   where: {
+   *     email: {
+   *       contains: "prisma.io",
+   *     },
+   *   },
+   *   orderBy: {
+   *     age: "asc",
+   *   },
+   *   take: 10,
+   * })
+  **/
+  aggregate<T extends AttendanceDailyAggregateArgs>(args: Prisma.Subset<T, AttendanceDailyAggregateArgs>): Prisma.PrismaPromise<GetAttendanceDailyAggregateType<T>>
+
+  /**
+   * Group by AttendanceDaily.
+   * Note, that providing `undefined` is treated as the value not being there.
+   * Read more here: https://pris.ly/d/null-undefined
+   * @param {AttendanceDailyGroupByArgs} args - Group by arguments.
+   * @example
+   * // Group by city, order by createdAt, get count
+   * const result = await prisma.user.groupBy({
+   *   by: ['city', 'createdAt'],
+   *   orderBy: {
+   *     createdAt: true
+   *   },
+   *   _count: {
+   *     _all: true
+   *   },
+   * })
+   * 
+  **/
+  groupBy<
+    T extends AttendanceDailyGroupByArgs,
+    HasSelectOrTake extends Prisma.Or<
+      Prisma.Extends<'skip', Prisma.Keys<T>>,
+      Prisma.Extends<'take', Prisma.Keys<T>>
+    >,
+    OrderByArg extends Prisma.True extends HasSelectOrTake
+      ? { orderBy: AttendanceDailyGroupByArgs['orderBy'] }
+      : { orderBy?: AttendanceDailyGroupByArgs['orderBy'] },
+    OrderFields extends Prisma.ExcludeUnderscoreKeys<Prisma.Keys<Prisma.MaybeTupleToUnion<T['orderBy']>>>,
+    ByFields extends Prisma.MaybeTupleToUnion<T['by']>,
+    ByValid extends Prisma.Has<ByFields, OrderFields>,
+    HavingFields extends Prisma.GetHavingFields<T['having']>,
+    HavingValid extends Prisma.Has<ByFields, HavingFields>,
+    ByEmpty extends T['by'] extends never[] ? Prisma.True : Prisma.False,
+    InputErrors extends ByEmpty extends Prisma.True
+    ? `Error: "by" must not be empty.`
+    : HavingValid extends Prisma.False
+    ? {
+        [P in HavingFields]: P extends ByFields
+          ? never
+          : P extends string
+          ? `Error: Field "${P}" used in "having" needs to be provided in "by".`
+          : [
+              Error,
+              'Field ',
+              P,
+              ` in "having" needs to be provided in "by"`,
+            ]
+      }[HavingFields]
+    : 'take' extends Prisma.Keys<T>
+    ? 'orderBy' extends Prisma.Keys<T>
+      ? ByValid extends Prisma.True
+        ? {}
+        : {
+            [P in OrderFields]: P extends ByFields
+              ? never
+              : `Error: Field "${P}" in "orderBy" needs to be provided in "by"`
+          }[OrderFields]
+      : 'Error: If you provide "take", you also need to provide "orderBy"'
+    : 'skip' extends Prisma.Keys<T>
+    ? 'orderBy' extends Prisma.Keys<T>
+      ? ByValid extends Prisma.True
+        ? {}
+        : {
+            [P in OrderFields]: P extends ByFields
+              ? never
+              : `Error: Field "${P}" in "orderBy" needs to be provided in "by"`
+          }[OrderFields]
+      : 'Error: If you provide "skip", you also need to provide "orderBy"'
+    : ByValid extends Prisma.True
+    ? {}
+    : {
+        [P in OrderFields]: P extends ByFields
+          ? never
+          : `Error: Field "${P}" in "orderBy" needs to be provided in "by"`
+      }[OrderFields]
+  >(args: Prisma.SubsetIntersection<T, AttendanceDailyGroupByArgs, OrderByArg> & InputErrors): {} extends InputErrors ? GetAttendanceDailyGroupByPayload<T> : Prisma.PrismaPromise<InputErrors>
+/**
+ * Fields of the AttendanceDaily model
+ */
+readonly fields: AttendanceDailyFieldRefs;
+}
+
+/**
+ * The delegate class that acts as a "Promise-like" for AttendanceDaily.
+ * Why is this prefixed with `Prisma__`?
+ * Because we want to prevent naming conflicts as mentioned in
+ * https://github.com/prisma/prisma-client-js/issues/707
+ */
+export interface Prisma__AttendanceDailyClient<T, Null = never, ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs, GlobalOmitOptions = {}> extends Prisma.PrismaPromise<T> {
+  readonly [Symbol.toStringTag]: "PrismaPromise"
+  siteEntity<T extends Prisma.SiteDefaultArgs<ExtArgs> = {}>(args?: Prisma.Subset<T, Prisma.SiteDefaultArgs<ExtArgs>>): Prisma.Prisma__SiteClient<runtime.Types.Result.GetResult<Prisma.$SitePayload<ExtArgs>, T, "findUniqueOrThrow", GlobalOmitOptions> | Null, Null, ExtArgs, GlobalOmitOptions>
+  siteWorkActivityStatusEntity<T extends Prisma.SiteWorkActivityStatusDefaultArgs<ExtArgs> = {}>(args?: Prisma.Subset<T, Prisma.SiteWorkActivityStatusDefaultArgs<ExtArgs>>): Prisma.Prisma__SiteWorkActivityStatusClient<runtime.Types.Result.GetResult<Prisma.$SiteWorkActivityStatusPayload<ExtArgs>, T, "findUniqueOrThrow", GlobalOmitOptions> | Null, Null, ExtArgs, GlobalOmitOptions>
+  /**
+   * Attaches callbacks for the resolution and/or rejection of the Promise.
+   * @param onfulfilled The callback to execute when the Promise is resolved.
+   * @param onrejected The callback to execute when the Promise is rejected.
+   * @returns A Promise for the completion of which ever callback is executed.
+   */
+  then<TResult1 = T, TResult2 = never>(onfulfilled?: ((value: T) => TResult1 | PromiseLike<TResult1>) | undefined | null, onrejected?: ((reason: any) => TResult2 | PromiseLike<TResult2>) | undefined | null): runtime.Types.Utils.JsPromise<TResult1 | TResult2>
+  /**
+   * Attaches a callback for only the rejection of the Promise.
+   * @param onrejected The callback to execute when the Promise is rejected.
+   * @returns A Promise for the completion of the callback.
+   */
+  catch<TResult = never>(onrejected?: ((reason: any) => TResult | PromiseLike<TResult>) | undefined | null): runtime.Types.Utils.JsPromise<T | TResult>
+  /**
+   * Attaches a callback that is invoked when the Promise is settled (fulfilled or rejected). The
+   * resolved value cannot be modified from the callback.
+   * @param onfinally The callback to execute when the Promise is settled (fulfilled or rejected).
+   * @returns A Promise for the completion of the callback.
+   */
+  finally(onfinally?: (() => void) | undefined | null): runtime.Types.Utils.JsPromise<T>
+}
+
+
+
+
+/**
+ * Fields of the AttendanceDaily model
+ */
+export interface AttendanceDailyFieldRefs {
+  readonly id: Prisma.FieldRef<"AttendanceDaily", 'String'>
+  readonly site: Prisma.FieldRef<"AttendanceDaily", 'String'>
+  readonly siteWorkActivityStatus: Prisma.FieldRef<"AttendanceDaily", 'String'>
+  readonly day: Prisma.FieldRef<"AttendanceDaily", 'String'>
+  readonly firstStartTime: Prisma.FieldRef<"AttendanceDaily", 'String'>
+}
+    
+
+// Custom InputTypes
+/**
+ * AttendanceDaily findUnique
+ */
+export type AttendanceDailyFindUniqueArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Select specific fields to fetch from the AttendanceDaily
+   */
+  select?: Prisma.AttendanceDailySelect<ExtArgs> | null
+  /**
+   * Omit specific fields from the AttendanceDaily
+   */
+  omit?: Prisma.AttendanceDailyOmit<ExtArgs> | null
+  /**
+   * Choose, which related nodes to fetch as well
+   */
+  include?: Prisma.AttendanceDailyInclude<ExtArgs> | null
+  /**
+   * Filter, which AttendanceDaily to fetch.
+   */
+  where: Prisma.AttendanceDailyWhereUniqueInput
+}
+
+/**
+ * AttendanceDaily findUniqueOrThrow
+ */
+export type AttendanceDailyFindUniqueOrThrowArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Select specific fields to fetch from the AttendanceDaily
+   */
+  select?: Prisma.AttendanceDailySelect<ExtArgs> | null
+  /**
+   * Omit specific fields from the AttendanceDaily
+   */
+  omit?: Prisma.AttendanceDailyOmit<ExtArgs> | null
+  /**
+   * Choose, which related nodes to fetch as well
+   */
+  include?: Prisma.AttendanceDailyInclude<ExtArgs> | null
+  /**
+   * Filter, which AttendanceDaily to fetch.
+   */
+  where: Prisma.AttendanceDailyWhereUniqueInput
+}
+
+/**
+ * AttendanceDaily findFirst
+ */
+export type AttendanceDailyFindFirstArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Select specific fields to fetch from the AttendanceDaily
+   */
+  select?: Prisma.AttendanceDailySelect<ExtArgs> | null
+  /**
+   * Omit specific fields from the AttendanceDaily
+   */
+  omit?: Prisma.AttendanceDailyOmit<ExtArgs> | null
+  /**
+   * Choose, which related nodes to fetch as well
+   */
+  include?: Prisma.AttendanceDailyInclude<ExtArgs> | null
+  /**
+   * Filter, which AttendanceDaily to fetch.
+   */
+  where?: Prisma.AttendanceDailyWhereInput
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/sorting Sorting Docs}
+   * 
+   * Determine the order of AttendanceDailies to fetch.
+   */
+  orderBy?: Prisma.AttendanceDailyOrderByWithRelationInput | Prisma.AttendanceDailyOrderByWithRelationInput[]
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/pagination#cursor-based-pagination Cursor Docs}
+   * 
+   * Sets the position for searching for AttendanceDailies.
+   */
+  cursor?: Prisma.AttendanceDailyWhereUniqueInput
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/pagination Pagination Docs}
+   * 
+   * Take `±n` AttendanceDailies from the position of the cursor.
+   */
+  take?: number
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/pagination Pagination Docs}
+   * 
+   * Skip the first `n` AttendanceDailies.
+   */
+  skip?: number
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/distinct Distinct Docs}
+   * 
+   * Filter by unique combinations of AttendanceDailies.
+   */
+  distinct?: Prisma.AttendanceDailyScalarFieldEnum | Prisma.AttendanceDailyScalarFieldEnum[]
+}
+
+/**
+ * AttendanceDaily findFirstOrThrow
+ */
+export type AttendanceDailyFindFirstOrThrowArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Select specific fields to fetch from the AttendanceDaily
+   */
+  select?: Prisma.AttendanceDailySelect<ExtArgs> | null
+  /**
+   * Omit specific fields from the AttendanceDaily
+   */
+  omit?: Prisma.AttendanceDailyOmit<ExtArgs> | null
+  /**
+   * Choose, which related nodes to fetch as well
+   */
+  include?: Prisma.AttendanceDailyInclude<ExtArgs> | null
+  /**
+   * Filter, which AttendanceDaily to fetch.
+   */
+  where?: Prisma.AttendanceDailyWhereInput
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/sorting Sorting Docs}
+   * 
+   * Determine the order of AttendanceDailies to fetch.
+   */
+  orderBy?: Prisma.AttendanceDailyOrderByWithRelationInput | Prisma.AttendanceDailyOrderByWithRelationInput[]
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/pagination#cursor-based-pagination Cursor Docs}
+   * 
+   * Sets the position for searching for AttendanceDailies.
+   */
+  cursor?: Prisma.AttendanceDailyWhereUniqueInput
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/pagination Pagination Docs}
+   * 
+   * Take `±n` AttendanceDailies from the position of the cursor.
+   */
+  take?: number
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/pagination Pagination Docs}
+   * 
+   * Skip the first `n` AttendanceDailies.
+   */
+  skip?: number
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/distinct Distinct Docs}
+   * 
+   * Filter by unique combinations of AttendanceDailies.
+   */
+  distinct?: Prisma.AttendanceDailyScalarFieldEnum | Prisma.AttendanceDailyScalarFieldEnum[]
+}
+
+/**
+ * AttendanceDaily findMany
+ */
+export type AttendanceDailyFindManyArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Select specific fields to fetch from the AttendanceDaily
+   */
+  select?: Prisma.AttendanceDailySelect<ExtArgs> | null
+  /**
+   * Omit specific fields from the AttendanceDaily
+   */
+  omit?: Prisma.AttendanceDailyOmit<ExtArgs> | null
+  /**
+   * Choose, which related nodes to fetch as well
+   */
+  include?: Prisma.AttendanceDailyInclude<ExtArgs> | null
+  /**
+   * Filter, which AttendanceDailies to fetch.
+   */
+  where?: Prisma.AttendanceDailyWhereInput
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/sorting Sorting Docs}
+   * 
+   * Determine the order of AttendanceDailies to fetch.
+   */
+  orderBy?: Prisma.AttendanceDailyOrderByWithRelationInput | Prisma.AttendanceDailyOrderByWithRelationInput[]
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/pagination#cursor-based-pagination Cursor Docs}
+   * 
+   * Sets the position for listing AttendanceDailies.
+   */
+  cursor?: Prisma.AttendanceDailyWhereUniqueInput
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/pagination Pagination Docs}
+   * 
+   * Take `±n` AttendanceDailies from the position of the cursor.
+   */
+  take?: number
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/pagination Pagination Docs}
+   * 
+   * Skip the first `n` AttendanceDailies.
+   */
+  skip?: number
+  distinct?: Prisma.AttendanceDailyScalarFieldEnum | Prisma.AttendanceDailyScalarFieldEnum[]
+}
+
+/**
+ * AttendanceDaily create
+ */
+export type AttendanceDailyCreateArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Select specific fields to fetch from the AttendanceDaily
+   */
+  select?: Prisma.AttendanceDailySelect<ExtArgs> | null
+  /**
+   * Omit specific fields from the AttendanceDaily
+   */
+  omit?: Prisma.AttendanceDailyOmit<ExtArgs> | null
+  /**
+   * Choose, which related nodes to fetch as well
+   */
+  include?: Prisma.AttendanceDailyInclude<ExtArgs> | null
+  /**
+   * The data needed to create a AttendanceDaily.
+   */
+  data: Prisma.XOR<Prisma.AttendanceDailyCreateInput, Prisma.AttendanceDailyUncheckedCreateInput>
+}
+
+/**
+ * AttendanceDaily createMany
+ */
+export type AttendanceDailyCreateManyArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * The data used to create many AttendanceDailies.
+   */
+  data: Prisma.AttendanceDailyCreateManyInput | Prisma.AttendanceDailyCreateManyInput[]
+  skipDuplicates?: boolean
+}
+
+/**
+ * AttendanceDaily update
+ */
+export type AttendanceDailyUpdateArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Select specific fields to fetch from the AttendanceDaily
+   */
+  select?: Prisma.AttendanceDailySelect<ExtArgs> | null
+  /**
+   * Omit specific fields from the AttendanceDaily
+   */
+  omit?: Prisma.AttendanceDailyOmit<ExtArgs> | null
+  /**
+   * Choose, which related nodes to fetch as well
+   */
+  include?: Prisma.AttendanceDailyInclude<ExtArgs> | null
+  /**
+   * The data needed to update a AttendanceDaily.
+   */
+  data: Prisma.XOR<Prisma.AttendanceDailyUpdateInput, Prisma.AttendanceDailyUncheckedUpdateInput>
+  /**
+   * Choose, which AttendanceDaily to update.
+   */
+  where: Prisma.AttendanceDailyWhereUniqueInput
+}
+
+/**
+ * AttendanceDaily updateMany
+ */
+export type AttendanceDailyUpdateManyArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * The data used to update AttendanceDailies.
+   */
+  data: Prisma.XOR<Prisma.AttendanceDailyUpdateManyMutationInput, Prisma.AttendanceDailyUncheckedUpdateManyInput>
+  /**
+   * Filter which AttendanceDailies to update
+   */
+  where?: Prisma.AttendanceDailyWhereInput
+  /**
+   * Limit how many AttendanceDailies to update.
+   */
+  limit?: number
+}
+
+/**
+ * AttendanceDaily upsert
+ */
+export type AttendanceDailyUpsertArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Select specific fields to fetch from the AttendanceDaily
+   */
+  select?: Prisma.AttendanceDailySelect<ExtArgs> | null
+  /**
+   * Omit specific fields from the AttendanceDaily
+   */
+  omit?: Prisma.AttendanceDailyOmit<ExtArgs> | null
+  /**
+   * Choose, which related nodes to fetch as well
+   */
+  include?: Prisma.AttendanceDailyInclude<ExtArgs> | null
+  /**
+   * The filter to search for the AttendanceDaily to update in case it exists.
+   */
+  where: Prisma.AttendanceDailyWhereUniqueInput
+  /**
+   * In case the AttendanceDaily found by the `where` argument doesn't exist, create a new AttendanceDaily with this data.
+   */
+  create: Prisma.XOR<Prisma.AttendanceDailyCreateInput, Prisma.AttendanceDailyUncheckedCreateInput>
+  /**
+   * In case the AttendanceDaily was found with the provided `where` argument, update it with this data.
+   */
+  update: Prisma.XOR<Prisma.AttendanceDailyUpdateInput, Prisma.AttendanceDailyUncheckedUpdateInput>
+}
+
+/**
+ * AttendanceDaily delete
+ */
+export type AttendanceDailyDeleteArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Select specific fields to fetch from the AttendanceDaily
+   */
+  select?: Prisma.AttendanceDailySelect<ExtArgs> | null
+  /**
+   * Omit specific fields from the AttendanceDaily
+   */
+  omit?: Prisma.AttendanceDailyOmit<ExtArgs> | null
+  /**
+   * Choose, which related nodes to fetch as well
+   */
+  include?: Prisma.AttendanceDailyInclude<ExtArgs> | null
+  /**
+   * Filter which AttendanceDaily to delete.
+   */
+  where: Prisma.AttendanceDailyWhereUniqueInput
+}
+
+/**
+ * AttendanceDaily deleteMany
+ */
+export type AttendanceDailyDeleteManyArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Filter which AttendanceDailies to delete
+   */
+  where?: Prisma.AttendanceDailyWhereInput
+  /**
+   * Limit how many AttendanceDailies to delete.
+   */
+  limit?: number
+}
+
+/**
+ * AttendanceDaily without action
+ */
+export type AttendanceDailyDefaultArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Select specific fields to fetch from the AttendanceDaily
+   */
+  select?: Prisma.AttendanceDailySelect<ExtArgs> | null
+  /**
+   * Omit specific fields from the AttendanceDaily
+   */
+  omit?: Prisma.AttendanceDailyOmit<ExtArgs> | null
+  /**
+   * Choose, which related nodes to fetch as well
+   */
+  include?: Prisma.AttendanceDailyInclude<ExtArgs> | null
+}
```

</details>

<details>
<summary><code>nest-server/apps/safety-tasks/src/shared/infrastructure/prisma/generated/models/AttendanceStatus.ts</code> · added · +1218 −0 · generated</summary>

```diff
@@ -0,0 +1,1218 @@
+
+/* !!! This is code generated by Prisma. Do not edit directly. !!! */
+/* eslint-disable */
+// biome-ignore-all lint: generated file
+// @ts-nocheck 
+/*
+ * This file exports the `AttendanceStatus` model and its related types.
+ *
+ * 🟢 You can import this file directly.
+ */
+import type * as runtime from "@prisma/client/runtime/client"
+import type * as $Enums from "../enums"
+import type * as Prisma from "../internal/prismaNamespace"
+
+/**
+ * Model AttendanceStatus
+ * 
+ */
+export type AttendanceStatusModel = runtime.Types.Result.DefaultSelection<Prisma.$AttendanceStatusPayload>
+
+export type AggregateAttendanceStatus = {
+  _count: AttendanceStatusCountAggregateOutputType | null
+  _min: AttendanceStatusMinAggregateOutputType | null
+  _max: AttendanceStatusMaxAggregateOutputType | null
+}
+
+export type AttendanceStatusMinAggregateOutputType = {
+  id: string | null
+  reportDate: Date | null
+  siteWorkActivityStatus: string | null
+  status: string | null
+  reportedBySystemReason: string | null
+}
+
+export type AttendanceStatusMaxAggregateOutputType = {
+  id: string | null
+  reportDate: Date | null
+  siteWorkActivityStatus: string | null
+  status: string | null
+  reportedBySystemReason: string | null
+}
+
+export type AttendanceStatusCountAggregateOutputType = {
+  id: number
+  reportDate: number
+  siteWorkActivityStatus: number
+  status: number
+  reportedBySystemReason: number
+  _all: number
+}
+
+
+export type AttendanceStatusMinAggregateInputType = {
+  id?: true
+  reportDate?: true
+  siteWorkActivityStatus?: true
+  status?: true
+  reportedBySystemReason?: true
+}
+
+export type AttendanceStatusMaxAggregateInputType = {
+  id?: true
+  reportDate?: true
+  siteWorkActivityStatus?: true
+  status?: true
+  reportedBySystemReason?: true
+}
+
+export type AttendanceStatusCountAggregateInputType = {
+  id?: true
+  reportDate?: true
+  siteWorkActivityStatus?: true
+  status?: true
+  reportedBySystemReason?: true
+  _all?: true
+}
+
+export type AttendanceStatusAggregateArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Filter which AttendanceStatus to aggregate.
+   */
+  where?: Prisma.AttendanceStatusWhereInput
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/sorting Sorting Docs}
+   * 
+   * Determine the order of AttendanceStatuses to fetch.
+   */
+  orderBy?: Prisma.AttendanceStatusOrderByWithRelationInput | Prisma.AttendanceStatusOrderByWithRelationInput[]
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/pagination#cursor-based-pagination Cursor Docs}
+   * 
+   * Sets the start position
+   */
+  cursor?: Prisma.AttendanceStatusWhereUniqueInput
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/pagination Pagination Docs}
+   * 
+   * Take `±n` AttendanceStatuses from the position of the cursor.
+   */
+  take?: number
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/pagination Pagination Docs}
+   * 
+   * Skip the first `n` AttendanceStatuses.
+   */
+  skip?: number
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/aggregations Aggregation Docs}
+   * 
+   * Count returned AttendanceStatuses
+  **/
+  _count?: true | AttendanceStatusCountAggregateInputType
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/aggregations Aggregation Docs}
+   * 
+   * Select which fields to find the minimum value
+  **/
+  _min?: AttendanceStatusMinAggregateInputType
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/aggregations Aggregation Docs}
+   * 
+   * Select which fields to find the maximum value
+  **/
+  _max?: AttendanceStatusMaxAggregateInputType
+}
+
+export type GetAttendanceStatusAggregateType<T extends AttendanceStatusAggregateArgs> = {
+      [P in keyof T & keyof AggregateAttendanceStatus]: P extends '_count' | 'count'
+    ? T[P] extends true
+      ? number
+      : Prisma.GetScalarType<T[P], AggregateAttendanceStatus[P]>
+    : Prisma.GetScalarType<T[P], AggregateAttendanceStatus[P]>
+}
+
+
+
+
+export type AttendanceStatusGroupByArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  where?: Prisma.AttendanceStatusWhereInput
+  orderBy?: Prisma.AttendanceStatusOrderByWithAggregationInput | Prisma.AttendanceStatusOrderByWithAggregationInput[]
+  by: Prisma.AttendanceStatusScalarFieldEnum[] | Prisma.AttendanceStatusScalarFieldEnum
+  having?: Prisma.AttendanceStatusScalarWhereWithAggregatesInput
+  take?: number
+  skip?: number
+  _count?: AttendanceStatusCountAggregateInputType | true
+  _min?: AttendanceStatusMinAggregateInputType
+  _max?: AttendanceStatusMaxAggregateInputType
+}
+
+export type AttendanceStatusGroupByOutputType = {
+  id: string
+  reportDate: Date
+  siteWorkActivityStatus: string
+  status: string
+  reportedBySystemReason: string | null
+  _count: AttendanceStatusCountAggregateOutputType | null
+  _min: AttendanceStatusMinAggregateOutputType | null
+  _max: AttendanceStatusMaxAggregateOutputType | null
+}
+
+type GetAttendanceStatusGroupByPayload<T extends AttendanceStatusGroupByArgs> = Prisma.PrismaPromise<
+  Array<
+    Prisma.PickEnumerable<AttendanceStatusGroupByOutputType, T['by']> &
+      {
+        [P in ((keyof T) & (keyof AttendanceStatusGroupByOutputType))]: P extends '_count'
+          ? T[P] extends boolean
+            ? number
+            : Prisma.GetScalarType<T[P], AttendanceStatusGroupByOutputType[P]>
+          : Prisma.GetScalarType<T[P], AttendanceStatusGroupByOutputType[P]>
+      }
+    >
+  >
+
+
+
+export type AttendanceStatusWhereInput = {
+  AND?: Prisma.AttendanceStatusWhereInput | Prisma.AttendanceStatusWhereInput[]
+  OR?: Prisma.AttendanceStatusWhereInput[]
+  NOT?: Prisma.AttendanceStatusWhereInput | Prisma.AttendanceStatusWhereInput[]
+  id?: Prisma.StringFilter<"AttendanceStatus"> | string
+  reportDate?: Prisma.DateTimeFilter<"AttendanceStatus"> | Date | string
+  siteWorkActivityStatus?: Prisma.StringFilter<"AttendanceStatus"> | string
+  status?: Prisma.StringFilter<"AttendanceStatus"> | string
+  reportedBySystemReason?: Prisma.StringNullableFilter<"AttendanceStatus"> | string | null
+  siteWorkActivityStatusEntity?: Prisma.XOR<Prisma.SiteWorkActivityStatusScalarRelationFilter, Prisma.SiteWorkActivityStatusWhereInput>
+}
+
+export type AttendanceStatusOrderByWithRelationInput = {
+  id?: Prisma.SortOrder
+  reportDate?: Prisma.SortOrder
+  siteWorkActivityStatus?: Prisma.SortOrder
+  status?: Prisma.SortOrder
+  reportedBySystemReason?: Prisma.SortOrderInput | Prisma.SortOrder
+  siteWorkActivityStatusEntity?: Prisma.SiteWorkActivityStatusOrderByWithRelationInput
+  _relevance?: Prisma.AttendanceStatusOrderByRelevanceInput
+}
+
+export type AttendanceStatusWhereUniqueInput = Prisma.AtLeast<{
+  id?: string
+  AND?: Prisma.AttendanceStatusWhereInput | Prisma.AttendanceStatusWhereInput[]
+  OR?: Prisma.AttendanceStatusWhereInput[]
+  NOT?: Prisma.AttendanceStatusWhereInput | Prisma.AttendanceStatusWhereInput[]
+  reportDate?: Prisma.DateTimeFilter<"AttendanceStatus"> | Date | string
+  siteWorkActivityStatus?: Prisma.StringFilter<"AttendanceStatus"> | string
+  status?: Prisma.StringFilter<"AttendanceStatus"> | string
+  reportedBySystemReason?: Prisma.StringNullableFilter<"AttendanceStatus"> | string | null
+  siteWorkActivityStatusEntity?: Prisma.XOR<Prisma.SiteWorkActivityStatusScalarRelationFilter, Prisma.SiteWorkActivityStatusWhereInput>
+}, "id" | "id">
+
+export type AttendanceStatusOrderByWithAggregationInput = {
+  id?: Prisma.SortOrder
+  reportDate?: Prisma.SortOrder
+  siteWorkActivityStatus?: Prisma.SortOrder
+  status?: Prisma.SortOrder
+  reportedBySystemReason?: Prisma.SortOrderInput | Prisma.SortOrder
+  _count?: Prisma.AttendanceStatusCountOrderByAggregateInput
+  _max?: Prisma.AttendanceStatusMaxOrderByAggregateInput
+  _min?: Prisma.AttendanceStatusMinOrderByAggregateInput
+}
+
+export type AttendanceStatusScalarWhereWithAggregatesInput = {
+  AND?: Prisma.AttendanceStatusScalarWhereWithAggregatesInput | Prisma.AttendanceStatusScalarWhereWithAggregatesInput[]
+  OR?: Prisma.AttendanceStatusScalarWhereWithAggregatesInput[]
+  NOT?: Prisma.AttendanceStatusScalarWhereWithAggregatesInput | Prisma.AttendanceStatusScalarWhereWithAggregatesInput[]
+  id?: Prisma.StringWithAggregatesFilter<"AttendanceStatus"> | string
+  reportDate?: Prisma.DateTimeWithAggregatesFilter<"AttendanceStatus"> | Date | string
+  siteWorkActivityStatus?: Prisma.StringWithAggregatesFilter<"AttendanceStatus"> | string
+  status?: Prisma.StringWithAggregatesFilter<"AttendanceStatus"> | string
+  reportedBySystemReason?: Prisma.StringNullableWithAggregatesFilter<"AttendanceStatus"> | string | null
+}
+
+export type AttendanceStatusCreateInput = {
+  id: string
+  reportDate: Date | string
+  status: string
+  reportedBySystemReason?: string | null
+  siteWorkActivityStatusEntity: Prisma.SiteWorkActivityStatusCreateNestedOneWithoutAttendanceStatusesInput
+}
+
+export type AttendanceStatusUncheckedCreateInput = {
+  id: string
+  reportDate: Date | string
+  siteWorkActivityStatus: string
+  status: string
+  reportedBySystemReason?: string | null
+}
+
+export type AttendanceStatusUpdateInput = {
+  id?: Prisma.StringFieldUpdateOperationsInput | string
+  reportDate?: Prisma.DateTimeFieldUpdateOperationsInput | Date | string
+  status?: Prisma.StringFieldUpdateOperationsInput | string
+  reportedBySystemReason?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+  siteWorkActivityStatusEntity?: Prisma.SiteWorkActivityStatusUpdateOneRequiredWithoutAttendanceStatusesNestedInput
+}
+
+export type AttendanceStatusUncheckedUpdateInput = {
+  id?: Prisma.StringFieldUpdateOperationsInput | string
+  reportDate?: Prisma.DateTimeFieldUpdateOperationsInput | Date | string
+  siteWorkActivityStatus?: Prisma.StringFieldUpdateOperationsInput | string
+  status?: Prisma.StringFieldUpdateOperationsInput | string
+  reportedBySystemReason?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+}
+
+export type AttendanceStatusCreateManyInput = {
+  id: string
+  reportDate: Date | string
+  siteWorkActivityStatus: string
+  status: string
+  reportedBySystemReason?: string | null
+}
+
+export type AttendanceStatusUpdateManyMutationInput = {
+  id?: Prisma.StringFieldUpdateOperationsInput | string
+  reportDate?: Prisma.DateTimeFieldUpdateOperationsInput | Date | string
+  status?: Prisma.StringFieldUpdateOperationsInput | string
+  reportedBySystemReason?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+}
+
+export type AttendanceStatusUncheckedUpdateManyInput = {
+  id?: Prisma.StringFieldUpdateOperationsInput | string
+  reportDate?: Prisma.DateTimeFieldUpdateOperationsInput | Date | string
+  siteWorkActivityStatus?: Prisma.StringFieldUpdateOperationsInput | string
+  status?: Prisma.StringFieldUpdateOperationsInput | string
+  reportedBySystemReason?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+}
+
+export type AttendanceStatusListRelationFilter = {
+  every?: Prisma.AttendanceStatusWhereInput
+  some?: Prisma.AttendanceStatusWhereInput
+  none?: Prisma.AttendanceStatusWhereInput
+}
+
+export type AttendanceStatusOrderByRelationAggregateInput = {
+  _count?: Prisma.SortOrder
+}
+
+export type AttendanceStatusOrderByRelevanceInput = {
+  fields: Prisma.AttendanceStatusOrderByRelevanceFieldEnum | Prisma.AttendanceStatusOrderByRelevanceFieldEnum[]
+  sort: Prisma.SortOrder
+  search: string
+}
+
+export type AttendanceStatusCountOrderByAggregateInput = {
+  id?: Prisma.SortOrder
+  reportDate?: Prisma.SortOrder
+  siteWorkActivityStatus?: Prisma.SortOrder
+  status?: Prisma.SortOrder
+  reportedBySystemReason?: Prisma.SortOrder
+}
+
+export type AttendanceStatusMaxOrderByAggregateInput = {
+  id?: Prisma.SortOrder
+  reportDate?: Prisma.SortOrder
+  siteWorkActivityStatus?: Prisma.SortOrder
+  status?: Prisma.SortOrder
+  reportedBySystemReason?: Prisma.SortOrder
+}
+
+export type AttendanceStatusMinOrderByAggregateInput = {
+  id?: Prisma.SortOrder
+  reportDate?: Prisma.SortOrder
+  siteWorkActivityStatus?: Prisma.SortOrder
+  status?: Prisma.SortOrder
+  reportedBySystemReason?: Prisma.SortOrder
+}
+
+export type AttendanceStatusCreateNestedManyWithoutSiteWorkActivityStatusEntityInput = {
+  create?: Prisma.XOR<Prisma.AttendanceStatusCreateWithoutSiteWorkActivityStatusEntityInput, Prisma.AttendanceStatusUncheckedCreateWithoutSiteWorkActivityStatusEntityInput> | Prisma.AttendanceStatusCreateWithoutSiteWorkActivityStatusEntityInput[] | Prisma.AttendanceStatusUncheckedCreateWithoutSiteWorkActivityStatusEntityInput[]
+  connectOrCreate?: Prisma.AttendanceStatusCreateOrConnectWithoutSiteWorkActivityStatusEntityInput | Prisma.AttendanceStatusCreateOrConnectWithoutSiteWorkActivityStatusEntityInput[]
+  createMany?: Prisma.AttendanceStatusCreateManySiteWorkActivityStatusEntityInputEnvelope
+  connect?: Prisma.AttendanceStatusWhereUniqueInput | Prisma.AttendanceStatusWhereUniqueInput[]
+}
+
+export type AttendanceStatusUncheckedCreateNestedManyWithoutSiteWorkActivityStatusEntityInput = {
+  create?: Prisma.XOR<Prisma.AttendanceStatusCreateWithoutSiteWorkActivityStatusEntityInput, Prisma.AttendanceStatusUncheckedCreateWithoutSiteWorkActivityStatusEntityInput> | Prisma.AttendanceStatusCreateWithoutSiteWorkActivityStatusEntityInput[] | Prisma.AttendanceStatusUncheckedCreateWithoutSiteWorkActivityStatusEntityInput[]
+  connectOrCreate?: Prisma.AttendanceStatusCreateOrConnectWithoutSiteWorkActivityStatusEntityInput | Prisma.AttendanceStatusCreateOrConnectWithoutSiteWorkActivityStatusEntityInput[]
+  createMany?: Prisma.AttendanceStatusCreateManySiteWorkActivityStatusEntityInputEnvelope
+  connect?: Prisma.AttendanceStatusWhereUniqueInput | Prisma.AttendanceStatusWhereUniqueInput[]
+}
+
+export type AttendanceStatusUpdateManyWithoutSiteWorkActivityStatusEntityNestedInput = {
+  create?: Prisma.XOR<Prisma.AttendanceStatusCreateWithoutSiteWorkActivityStatusEntityInput, Prisma.AttendanceStatusUncheckedCreateWithoutSiteWorkActivityStatusEntityInput> | Prisma.AttendanceStatusCreateWithoutSiteWorkActivityStatusEntityInput[] | Prisma.AttendanceStatusUncheckedCreateWithoutSiteWorkActivityStatusEntityInput[]
+  connectOrCreate?: Prisma.AttendanceStatusCreateOrConnectWithoutSiteWorkActivityStatusEntityInput | Prisma.AttendanceStatusCreateOrConnectWithoutSiteWorkActivityStatusEntityInput[]
+  upsert?: Prisma.AttendanceStatusUpsertWithWhereUniqueWithoutSiteWorkActivityStatusEntityInput | Prisma.AttendanceStatusUpsertWithWhereUniqueWithoutSiteWorkActivityStatusEntityInput[]
+  createMany?: Prisma.AttendanceStatusCreateManySiteWorkActivityStatusEntityInputEnvelope
+  set?: Prisma.AttendanceStatusWhereUniqueInput | Prisma.AttendanceStatusWhereUniqueInput[]
+  disconnect?: Prisma.AttendanceStatusWhereUniqueInput | Prisma.AttendanceStatusWhereUniqueInput[]
+  delete?: Prisma.AttendanceStatusWhereUniqueInput | Prisma.AttendanceStatusWhereUniqueInput[]
+  connect?: Prisma.AttendanceStatusWhereUniqueInput | Prisma.AttendanceStatusWhereUniqueInput[]
+  update?: Prisma.AttendanceStatusUpdateWithWhereUniqueWithoutSiteWorkActivityStatusEntityInput | Prisma.AttendanceStatusUpdateWithWhereUniqueWithoutSiteWorkActivityStatusEntityInput[]
+  updateMany?: Prisma.AttendanceStatusUpdateManyWithWhereWithoutSiteWorkActivityStatusEntityInput | Prisma.AttendanceStatusUpdateManyWithWhereWithoutSiteWorkActivityStatusEntityInput[]
+  deleteMany?: Prisma.AttendanceStatusScalarWhereInput | Prisma.AttendanceStatusScalarWhereInput[]
+}
+
+export type AttendanceStatusUncheckedUpdateManyWithoutSiteWorkActivityStatusEntityNestedInput = {
+  create?: Prisma.XOR<Prisma.AttendanceStatusCreateWithoutSiteWorkActivityStatusEntityInput, Prisma.AttendanceStatusUncheckedCreateWithoutSiteWorkActivityStatusEntityInput> | Prisma.AttendanceStatusCreateWithoutSiteWorkActivityStatusEntityInput[] | Prisma.AttendanceStatusUncheckedCreateWithoutSiteWorkActivityStatusEntityInput[]
+  connectOrCreate?: Prisma.AttendanceStatusCreateOrConnectWithoutSiteWorkActivityStatusEntityInput | Prisma.AttendanceStatusCreateOrConnectWithoutSiteWorkActivityStatusEntityInput[]
+  upsert?: Prisma.AttendanceStatusUpsertWithWhereUniqueWithoutSiteWorkActivityStatusEntityInput | Prisma.AttendanceStatusUpsertWithWhereUniqueWithoutSiteWorkActivityStatusEntityInput[]
+  createMany?: Prisma.AttendanceStatusCreateManySiteWorkActivityStatusEntityInputEnvelope
+  set?: Prisma.AttendanceStatusWhereUniqueInput | Prisma.AttendanceStatusWhereUniqueInput[]
+  disconnect?: Prisma.AttendanceStatusWhereUniqueInput | Prisma.AttendanceStatusWhereUniqueInput[]
+  delete?: Prisma.AttendanceStatusWhereUniqueInput | Prisma.AttendanceStatusWhereUniqueInput[]
+  connect?: Prisma.AttendanceStatusWhereUniqueInput | Prisma.AttendanceStatusWhereUniqueInput[]
+  update?: Prisma.AttendanceStatusUpdateWithWhereUniqueWithoutSiteWorkActivityStatusEntityInput | Prisma.AttendanceStatusUpdateWithWhereUniqueWithoutSiteWorkActivityStatusEntityInput[]
+  updateMany?: Prisma.AttendanceStatusUpdateManyWithWhereWithoutSiteWorkActivityStatusEntityInput | Prisma.AttendanceStatusUpdateManyWithWhereWithoutSiteWorkActivityStatusEntityInput[]
+  deleteMany?: Prisma.AttendanceStatusScalarWhereInput | Prisma.AttendanceStatusScalarWhereInput[]
+}
+
+export type AttendanceStatusCreateWithoutSiteWorkActivityStatusEntityInput = {
+  id: string
+  reportDate: Date | string
+  status: string
+  reportedBySystemReason?: string | null
+}
+
+export type AttendanceStatusUncheckedCreateWithoutSiteWorkActivityStatusEntityInput = {
+  id: string
+  reportDate: Date | string
+  status: string
+  reportedBySystemReason?: string | null
+}
+
+export type AttendanceStatusCreateOrConnectWithoutSiteWorkActivityStatusEntityInput = {
+  where: Prisma.AttendanceStatusWhereUniqueInput
+  create: Prisma.XOR<Prisma.AttendanceStatusCreateWithoutSiteWorkActivityStatusEntityInput, Prisma.AttendanceStatusUncheckedCreateWithoutSiteWorkActivityStatusEntityInput>
+}
+
+export type AttendanceStatusCreateManySiteWorkActivityStatusEntityInputEnvelope = {
+  data: Prisma.AttendanceStatusCreateManySiteWorkActivityStatusEntityInput | Prisma.AttendanceStatusCreateManySiteWorkActivityStatusEntityInput[]
+  skipDuplicates?: boolean
+}
+
+export type AttendanceStatusUpsertWithWhereUniqueWithoutSiteWorkActivityStatusEntityInput = {
+  where: Prisma.AttendanceStatusWhereUniqueInput
+  update: Prisma.XOR<Prisma.AttendanceStatusUpdateWithoutSiteWorkActivityStatusEntityInput, Prisma.AttendanceStatusUncheckedUpdateWithoutSiteWorkActivityStatusEntityInput>
+  create: Prisma.XOR<Prisma.AttendanceStatusCreateWithoutSiteWorkActivityStatusEntityInput, Prisma.AttendanceStatusUncheckedCreateWithoutSiteWorkActivityStatusEntityInput>
+}
+
+export type AttendanceStatusUpdateWithWhereUniqueWithoutSiteWorkActivityStatusEntityInput = {
+  where: Prisma.AttendanceStatusWhereUniqueInput
+  data: Prisma.XOR<Prisma.AttendanceStatusUpdateWithoutSiteWorkActivityStatusEntityInput, Prisma.AttendanceStatusUncheckedUpdateWithoutSiteWorkActivityStatusEntityInput>
+}
+
+export type AttendanceStatusUpdateManyWithWhereWithoutSiteWorkActivityStatusEntityInput = {
+  where: Prisma.AttendanceStatusScalarWhereInput
+  data: Prisma.XOR<Prisma.AttendanceStatusUpdateManyMutationInput, Prisma.AttendanceStatusUncheckedUpdateManyWithoutSiteWorkActivityStatusEntityInput>
+}
+
+export type AttendanceStatusScalarWhereInput = {
+  AND?: Prisma.AttendanceStatusScalarWhereInput | Prisma.AttendanceStatusScalarWhereInput[]
+  OR?: Prisma.AttendanceStatusScalarWhereInput[]
+  NOT?: Prisma.AttendanceStatusScalarWhereInput | Prisma.AttendanceStatusScalarWhereInput[]
+  id?: Prisma.StringFilter<"AttendanceStatus"> | string
+  reportDate?: Prisma.DateTimeFilter<"AttendanceStatus"> | Date | string
+  siteWorkActivityStatus?: Prisma.StringFilter<"AttendanceStatus"> | string
+  status?: Prisma.StringFilter<"AttendanceStatus"> | string
+  reportedBySystemReason?: Prisma.StringNullableFilter<"AttendanceStatus"> | string | null
+}
+
+export type AttendanceStatusCreateManySiteWorkActivityStatusEntityInput = {
+  id: string
+  reportDate: Date | string
+  status: string
+  reportedBySystemReason?: string | null
+}
+
+export type AttendanceStatusUpdateWithoutSiteWorkActivityStatusEntityInput = {
+  id?: Prisma.StringFieldUpdateOperationsInput | string
+  reportDate?: Prisma.DateTimeFieldUpdateOperationsInput | Date | string
+  status?: Prisma.StringFieldUpdateOperationsInput | string
+  reportedBySystemReason?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+}
+
+export type AttendanceStatusUncheckedUpdateWithoutSiteWorkActivityStatusEntityInput = {
+  id?: Prisma.StringFieldUpdateOperationsInput | string
+  reportDate?: Prisma.DateTimeFieldUpdateOperationsInput | Date | string
+  status?: Prisma.StringFieldUpdateOperationsInput | string
+  reportedBySystemReason?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+}
+
+export type AttendanceStatusUncheckedUpdateManyWithoutSiteWorkActivityStatusEntityInput = {
+  id?: Prisma.StringFieldUpdateOperationsInput | string
+  reportDate?: Prisma.DateTimeFieldUpdateOperationsInput | Date | string
+  status?: Prisma.StringFieldUpdateOperationsInput | string
+  reportedBySystemReason?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+}
+
+
+
+export type AttendanceStatusSelect<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = runtime.Types.Extensions.GetSelect<{
+  id?: boolean
+  reportDate?: boolean
+  siteWorkActivityStatus?: boolean
+  status?: boolean
+  reportedBySystemReason?: boolean
+  siteWorkActivityStatusEntity?: boolean | Prisma.SiteWorkActivityStatusDefaultArgs<ExtArgs>
+}, ExtArgs["result"]["attendanceStatus"]>
+
+
+
+export type AttendanceStatusSelectScalar = {
+  id?: boolean
+  reportDate?: boolean
+  siteWorkActivityStatus?: boolean
+  status?: boolean
+  reportedBySystemReason?: boolean
+}
+
+export type AttendanceStatusOmit<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = runtime.Types.Extensions.GetOmit<"id" | "reportDate" | "siteWorkActivityStatus" | "status" | "reportedBySystemReason", ExtArgs["result"]["attendanceStatus"]>
+export type AttendanceStatusInclude<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  siteWorkActivityStatusEntity?: boolean | Prisma.SiteWorkActivityStatusDefaultArgs<ExtArgs>
+}
+
+export type $AttendanceStatusPayload<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  name: "AttendanceStatus"
+  objects: {
+    siteWorkActivityStatusEntity: Prisma.$SiteWorkActivityStatusPayload<ExtArgs>
+  }
+  scalars: runtime.Types.Extensions.GetPayloadResult<{
+    id: string
+    reportDate: Date
+    siteWorkActivityStatus: string
+    status: string
+    reportedBySystemReason: string | null
+  }, ExtArgs["result"]["attendanceStatus"]>
+  composites: {}
+}
+
+export type AttendanceStatusGetPayload<S extends boolean | null | undefined | AttendanceStatusDefaultArgs> = runtime.Types.Result.GetResult<Prisma.$AttendanceStatusPayload, S>
+
+export type AttendanceStatusCountArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> =
+  Omit<AttendanceStatusFindManyArgs, 'select' | 'include' | 'distinct' | 'omit'> & {
+    select?: AttendanceStatusCountAggregateInputType | true
+  }
+
+export interface AttendanceStatusDelegate<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs, GlobalOmitOptions = {}> {
+  [K: symbol]: { types: Prisma.TypeMap<ExtArgs>['model']['AttendanceStatus'], meta: { name: 'AttendanceStatus' } }
+  /**
+   * Find zero or one AttendanceStatus that matches the filter.
+   * @param {AttendanceStatusFindUniqueArgs} args - Arguments to find a AttendanceStatus
+   * @example
+   * // Get one AttendanceStatus
+   * const attendanceStatus = await prisma.attendanceStatus.findUnique({
+   *   where: {
+   *     // ... provide filter here
+   *   }
+   * })
+   */
+  findUnique<T extends AttendanceStatusFindUniqueArgs>(args: Prisma.SelectSubset<T, AttendanceStatusFindUniqueArgs<ExtArgs>>): Prisma.Prisma__AttendanceStatusClient<runtime.Types.Result.GetResult<Prisma.$AttendanceStatusPayload<ExtArgs>, T, "findUnique", GlobalOmitOptions> | null, null, ExtArgs, GlobalOmitOptions>
+
+  /**
+   * Find one AttendanceStatus that matches the filter or throw an error with `error.code='P2025'`
+   * if no matches were found.
+   * @param {AttendanceStatusFindUniqueOrThrowArgs} args - Arguments to find a AttendanceStatus
+   * @example
+   * // Get one AttendanceStatus
+   * const attendanceStatus = await prisma.attendanceStatus.findUniqueOrThrow({
+   *   where: {
+   *     // ... provide filter here
+   *   }
+   * })
+   */
+  findUniqueOrThrow<T extends AttendanceStatusFindUniqueOrThrowArgs>(args: Prisma.SelectSubset<T, AttendanceStatusFindUniqueOrThrowArgs<ExtArgs>>): Prisma.Prisma__AttendanceStatusClient<runtime.Types.Result.GetResult<Prisma.$AttendanceStatusPayload<ExtArgs>, T, "findUniqueOrThrow", GlobalOmitOptions>, never, ExtArgs, GlobalOmitOptions>
+
+  /**
+   * Find the first AttendanceStatus that matches the filter.
+   * Note, that providing `undefined` is treated as the value not being there.
+   * Read more here: https://pris.ly/d/null-undefined
+   * @param {AttendanceStatusFindFirstArgs} args - Arguments to find a AttendanceStatus
+   * @example
+   * // Get one AttendanceStatus
+   * const attendanceStatus = await prisma.attendanceStatus.findFirst({
+   *   where: {
+   *     // ... provide filter here
+   *   }
+   * })
+   */
+  findFirst<T extends AttendanceStatusFindFirstArgs>(args?: Prisma.SelectSubset<T, AttendanceStatusFindFirstArgs<ExtArgs>>): Prisma.Prisma__AttendanceStatusClient<runtime.Types.Result.GetResult<Prisma.$AttendanceStatusPayload<ExtArgs>, T, "findFirst", GlobalOmitOptions> | null, null, ExtArgs, GlobalOmitOptions>
+
+  /**
+   * Find the first AttendanceStatus that matches the filter or
+   * throw `PrismaKnownClientError` with `P2025` code if no matches were found.
+   * Note, that providing `undefined` is treated as the value not being there.
+   * Read more here: https://pris.ly/d/null-undefined
+   * @param {AttendanceStatusFindFirstOrThrowArgs} args - Arguments to find a AttendanceStatus
+   * @example
+   * // Get one AttendanceStatus
+   * const attendanceStatus = await prisma.attendanceStatus.findFirstOrThrow({
+   *   where: {
+   *     // ... provide filter here
+   *   }
+   * })
+   */
+  findFirstOrThrow<T extends AttendanceStatusFindFirstOrThrowArgs>(args?: Prisma.SelectSubset<T, AttendanceStatusFindFirstOrThrowArgs<ExtArgs>>): Prisma.Prisma__AttendanceStatusClient<runtime.Types.Result.GetResult<Prisma.$AttendanceStatusPayload<ExtArgs>, T, "findFirstOrThrow", GlobalOmitOptions>, never, ExtArgs, GlobalOmitOptions>
+
+  /**
+   * Find zero or more AttendanceStatuses that matches the filter.
+   * Note, that providing `undefined` is treated as the value not being there.
+   * Read more here: https://pris.ly/d/null-undefined
+   * @param {AttendanceStatusFindManyArgs} args - Arguments to filter and select certain fields only.
+   * @example
+   * // Get all AttendanceStatuses
+   * const attendanceStatuses = await prisma.attendanceStatus.findMany()
+   * 
+   * // Get first 10 AttendanceStatuses
+   * const attendanceStatuses = await prisma.attendanceStatus.findMany({ take: 10 })
+   * 
+   * // Only select the `id`
+   * const attendanceStatusWithIdOnly = await prisma.attendanceStatus.findMany({ select: { id: true } })
+   * 
+   */
+  findMany<T extends AttendanceStatusFindManyArgs>(args?: Prisma.SelectSubset<T, AttendanceStatusFindManyArgs<ExtArgs>>): Prisma.PrismaPromise<runtime.Types.Result.GetResult<Prisma.$AttendanceStatusPayload<ExtArgs>, T, "findMany", GlobalOmitOptions>>
+
+  /**
+   * Create a AttendanceStatus.
+   * @param {AttendanceStatusCreateArgs} args - Arguments to create a AttendanceStatus.
+   * @example
+   * // Create one AttendanceStatus
+   * const AttendanceStatus = await prisma.attendanceStatus.create({
+   *   data: {
+   *     // ... data to create a AttendanceStatus
+   *   }
+   * })
+   * 
+   */
+  create<T extends AttendanceStatusCreateArgs>(args: Prisma.SelectSubset<T, AttendanceStatusCreateArgs<ExtArgs>>): Prisma.Prisma__AttendanceStatusClient<runtime.Types.Result.GetResult<Prisma.$AttendanceStatusPayload<ExtArgs>, T, "create", GlobalOmitOptions>, never, ExtArgs, GlobalOmitOptions>
+
+  /**
+   * Create many AttendanceStatuses.
+   * @param {AttendanceStatusCreateManyArgs} args - Arguments to create many AttendanceStatuses.
+   * @example
+   * // Create many AttendanceStatuses
+   * const attendanceStatus = await prisma.attendanceStatus.createMany({
+   *   data: [
+   *     // ... provide data here
+   *   ]
+   * })
+   *     
+   */
+  createMany<T extends AttendanceStatusCreateManyArgs>(args?: Prisma.SelectSubset<T, AttendanceStatusCreateManyArgs<ExtArgs>>): Prisma.PrismaPromise<Prisma.BatchPayload>
+
+  /**
+   * Delete a AttendanceStatus.
+   * @param {AttendanceStatusDeleteArgs} args - Arguments to delete one AttendanceStatus.
+   * @example
+   * // Delete one AttendanceStatus
+   * const AttendanceStatus = await prisma.attendanceStatus.delete({
+   *   where: {
+   *     // ... filter to delete one AttendanceStatus
+   *   }
+   * })
+   * 
+   */
+  delete<T extends AttendanceStatusDeleteArgs>(args: Prisma.SelectSubset<T, AttendanceStatusDeleteArgs<ExtArgs>>): Prisma.Prisma__AttendanceStatusClient<runtime.Types.Result.GetResult<Prisma.$AttendanceStatusPayload<ExtArgs>, T, "delete", GlobalOmitOptions>, never, ExtArgs, GlobalOmitOptions>
+
+  /**
+   * Update one AttendanceStatus.
+   * @param {AttendanceStatusUpdateArgs} args - Arguments to update one AttendanceStatus.
+   * @example
+   * // Update one AttendanceStatus
+   * const attendanceStatus = await prisma.attendanceStatus.update({
+   *   where: {
+   *     // ... provide filter here
+   *   },
+   *   data: {
+   *     // ... provide data here
+   *   }
+   * })
+   * 
+   */
+  update<T extends AttendanceStatusUpdateArgs>(args: Prisma.SelectSubset<T, AttendanceStatusUpdateArgs<ExtArgs>>): Prisma.Prisma__AttendanceStatusClient<runtime.Types.Result.GetResult<Prisma.$AttendanceStatusPayload<ExtArgs>, T, "update", GlobalOmitOptions>, never, ExtArgs, GlobalOmitOptions>
+
+  /**
+   * Delete zero or more AttendanceStatuses.
+   * @param {AttendanceStatusDeleteManyArgs} args - Arguments to filter AttendanceStatuses to delete.
+   * @example
+   * // Delete a few AttendanceStatuses
+   * const { count } = await prisma.attendanceStatus.deleteMany({
+   *   where: {
+   *     // ... provide filter here
+   *   }
+   * })
+   * 
+   */
+  deleteMany<T extends AttendanceStatusDeleteManyArgs>(args?: Prisma.SelectSubset<T, AttendanceStatusDeleteManyArgs<ExtArgs>>): Prisma.PrismaPromise<Prisma.BatchPayload>
+
+  /**
+   * Update zero or more AttendanceStatuses.
+   * Note, that providing `undefined` is treated as the value not being there.
+   * Read more here: https://pris.ly/d/null-undefined
+   * @param {AttendanceStatusUpdateManyArgs} args - Arguments to update one or more rows.
+   * @example
+   * // Update many AttendanceStatuses
+   * const attendanceStatus = await prisma.attendanceStatus.updateMany({
+   *   where: {
+   *     // ... provide filter here
+   *   },
+   *   data: {
+   *     // ... provide data here
+   *   }
+   * })
+   * 
+   */
+  updateMany<T extends AttendanceStatusUpdateManyArgs>(args: Prisma.SelectSubset<T, AttendanceStatusUpdateManyArgs<ExtArgs>>): Prisma.PrismaPromise<Prisma.BatchPayload>
+
+  /**
+   * Create or update one AttendanceStatus.
+   * @param {AttendanceStatusUpsertArgs} args - Arguments to update or create a AttendanceStatus.
+   * @example
+   * // Update or create a AttendanceStatus
+   * const attendanceStatus = await prisma.attendanceStatus.upsert({
+   *   create: {
+   *     // ... data to create a AttendanceStatus
+   *   },
+   *   update: {
+   *     // ... in case it already exists, update
+   *   },
+   *   where: {
+   *     // ... the filter for the AttendanceStatus we want to update
+   *   }
+   * })
+   */
+  upsert<T extends AttendanceStatusUpsertArgs>(args: Prisma.SelectSubset<T, AttendanceStatusUpsertArgs<ExtArgs>>): Prisma.Prisma__AttendanceStatusClient<runtime.Types.Result.GetResult<Prisma.$AttendanceStatusPayload<ExtArgs>, T, "upsert", GlobalOmitOptions>, never, ExtArgs, GlobalOmitOptions>
+
+
+  /**
+   * Count the number of AttendanceStatuses.
+   * Note, that providing `undefined` is treated as the value not being there.
+   * Read more here: https://pris.ly/d/null-undefined
+   * @param {AttendanceStatusCountArgs} args - Arguments to filter AttendanceStatuses to count.
+   * @example
+   * // Count the number of AttendanceStatuses
+   * const count = await prisma.attendanceStatus.count({
+   *   where: {
+   *     // ... the filter for the AttendanceStatuses we want to count
+   *   }
+   * })
+  **/
+  count<T extends AttendanceStatusCountArgs>(
+    args?: Prisma.Subset<T, AttendanceStatusCountArgs>,
+  ): Prisma.PrismaPromise<
+    T extends runtime.Types.Utils.Record<'select', any>
+      ? T['select'] extends true
+        ? number
+        : Prisma.GetScalarType<T['select'], AttendanceStatusCountAggregateOutputType>
+      : number
+  >
+
+  /**
+   * Allows you to perform aggregations operations on a AttendanceStatus.
+   * Note, that providing `undefined` is treated as the value not being there.
+   * Read more here: https://pris.ly/d/null-undefined
+   * @param {AttendanceStatusAggregateArgs} args - Select which aggregations you would like to apply and on what fields.
+   * @example
+   * // Ordered by age ascending
+   * // Where email contains prisma.io
+   * // Limited to the 10 users
+   * const aggregations = await prisma.user.aggregate({
+   *   _avg: {
+   *     age: true,
+   *   },
+   *   where: {
+   *     email: {
+   *       contains: "prisma.io",
+   *     },
+   *   },
+   *   orderBy: {
+   *     age: "asc",
+   *   },
+   *   take: 10,
+   * })
+  **/
+  aggregate<T extends AttendanceStatusAggregateArgs>(args: Prisma.Subset<T, AttendanceStatusAggregateArgs>): Prisma.PrismaPromise<GetAttendanceStatusAggregateType<T>>
+
+  /**
+   * Group by AttendanceStatus.
+   * Note, that providing `undefined` is treated as the value not being there.
+   * Read more here: https://pris.ly/d/null-undefined
+   * @param {AttendanceStatusGroupByArgs} args - Group by arguments.
+   * @example
+   * // Group by city, order by createdAt, get count
+   * const result = await prisma.user.groupBy({
+   *   by: ['city', 'createdAt'],
+   *   orderBy: {
+   *     createdAt: true
+   *   },
+   *   _count: {
+   *     _all: true
+   *   },
+   * })
+   * 
+  **/
+  groupBy<
+    T extends AttendanceStatusGroupByArgs,
+    HasSelectOrTake extends Prisma.Or<
+      Prisma.Extends<'skip', Prisma.Keys<T>>,
+      Prisma.Extends<'take', Prisma.Keys<T>>
+    >,
+    OrderByArg extends Prisma.True extends HasSelectOrTake
+      ? { orderBy: AttendanceStatusGroupByArgs['orderBy'] }
+      : { orderBy?: AttendanceStatusGroupByArgs['orderBy'] },
+    OrderFields extends Prisma.ExcludeUnderscoreKeys<Prisma.Keys<Prisma.MaybeTupleToUnion<T['orderBy']>>>,
+    ByFields extends Prisma.MaybeTupleToUnion<T['by']>,
+    ByValid extends Prisma.Has<ByFields, OrderFields>,
+    HavingFields extends Prisma.GetHavingFields<T['having']>,
+    HavingValid extends Prisma.Has<ByFields, HavingFields>,
+    ByEmpty extends T['by'] extends never[] ? Prisma.True : Prisma.False,
+    InputErrors extends ByEmpty extends Prisma.True
+    ? `Error: "by" must not be empty.`
+    : HavingValid extends Prisma.False
+    ? {
+        [P in HavingFields]: P extends ByFields
+          ? never
+          : P extends string
+          ? `Error: Field "${P}" used in "having" needs to be provided in "by".`
+          : [
+              Error,
+              'Field ',
+              P,
+              ` in "having" needs to be provided in "by"`,
+            ]
+      }[HavingFields]
+    : 'take' extends Prisma.Keys<T>
+    ? 'orderBy' extends Prisma.Keys<T>
+      ? ByValid extends Prisma.True
+        ? {}
+        : {
+            [P in OrderFields]: P extends ByFields
+              ? never
+              : `Error: Field "${P}" in "orderBy" needs to be provided in "by"`
+          }[OrderFields]
+      : 'Error: If you provide "take", you also need to provide "orderBy"'
+    : 'skip' extends Prisma.Keys<T>
+    ? 'orderBy' extends Prisma.Keys<T>
+      ? ByValid extends Prisma.True
+        ? {}
+        : {
+            [P in OrderFields]: P extends ByFields
+              ? never
+              : `Error: Field "${P}" in "orderBy" needs to be provided in "by"`
+          }[OrderFields]
+      : 'Error: If you provide "skip", you also need to provide "orderBy"'
+    : ByValid extends Prisma.True
+    ? {}
+    : {
+        [P in OrderFields]: P extends ByFields
+          ? never
+          : `Error: Field "${P}" in "orderBy" needs to be provided in "by"`
+      }[OrderFields]
+  >(args: Prisma.SubsetIntersection<T, AttendanceStatusGroupByArgs, OrderByArg> & InputErrors): {} extends InputErrors ? GetAttendanceStatusGroupByPayload<T> : Prisma.PrismaPromise<InputErrors>
+/**
+ * Fields of the AttendanceStatus model
+ */
+readonly fields: AttendanceStatusFieldRefs;
+}
+
+/**
+ * The delegate class that acts as a "Promise-like" for AttendanceStatus.
+ * Why is this prefixed with `Prisma__`?
+ * Because we want to prevent naming conflicts as mentioned in
+ * https://github.com/prisma/prisma-client-js/issues/707
+ */
+export interface Prisma__AttendanceStatusClient<T, Null = never, ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs, GlobalOmitOptions = {}> extends Prisma.PrismaPromise<T> {
+  readonly [Symbol.toStringTag]: "PrismaPromise"
+  siteWorkActivityStatusEntity<T extends Prisma.SiteWorkActivityStatusDefaultArgs<ExtArgs> = {}>(args?: Prisma.Subset<T, Prisma.SiteWorkActivityStatusDefaultArgs<ExtArgs>>): Prisma.Prisma__SiteWorkActivityStatusClient<runtime.Types.Result.GetResult<Prisma.$SiteWorkActivityStatusPayload<ExtArgs>, T, "findUniqueOrThrow", GlobalOmitOptions> | Null, Null, ExtArgs, GlobalOmitOptions>
+  /**
+   * Attaches callbacks for the resolution and/or rejection of the Promise.
+   * @param onfulfilled The callback to execute when the Promise is resolved.
+   * @param onrejected The callback to execute when the Promise is rejected.
+   * @returns A Promise for the completion of which ever callback is executed.
+   */
+  then<TResult1 = T, TResult2 = never>(onfulfilled?: ((value: T) => TResult1 | PromiseLike<TResult1>) | undefined | null, onrejected?: ((reason: any) => TResult2 | PromiseLike<TResult2>) | undefined | null): runtime.Types.Utils.JsPromise<TResult1 | TResult2>
+  /**
+   * Attaches a callback for only the rejection of the Promise.
+   * @param onrejected The callback to execute when the Promise is rejected.
+   * @returns A Promise for the completion of the callback.
+   */
+  catch<TResult = never>(onrejected?: ((reason: any) => TResult | PromiseLike<TResult>) | undefined | null): runtime.Types.Utils.JsPromise<T | TResult>
+  /**
+   * Attaches a callback that is invoked when the Promise is settled (fulfilled or rejected). The
+   * resolved value cannot be modified from the callback.
+   * @param onfinally The callback to execute when the Promise is settled (fulfilled or rejected).
+   * @returns A Promise for the completion of the callback.
+   */
+  finally(onfinally?: (() => void) | undefined | null): runtime.Types.Utils.JsPromise<T>
+}
+
+
+
+
+/**
+ * Fields of the AttendanceStatus model
+ */
+export interface AttendanceStatusFieldRefs {
+  readonly id: Prisma.FieldRef<"AttendanceStatus", 'String'>
+  readonly reportDate: Prisma.FieldRef<"AttendanceStatus", 'DateTime'>
+  readonly siteWorkActivityStatus: Prisma.FieldRef<"AttendanceStatus", 'String'>
+  readonly status: Prisma.FieldRef<"AttendanceStatus", 'String'>
+  readonly reportedBySystemReason: Prisma.FieldRef<"AttendanceStatus", 'String'>
+}
+    
+
+// Custom InputTypes
+/**
+ * AttendanceStatus findUnique
+ */
+export type AttendanceStatusFindUniqueArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Select specific fields to fetch from the AttendanceStatus
+   */
+  select?: Prisma.AttendanceStatusSelect<ExtArgs> | null
+  /**
+   * Omit specific fields from the AttendanceStatus
+   */
+  omit?: Prisma.AttendanceStatusOmit<ExtArgs> | null
+  /**
+   * Choose, which related nodes to fetch as well
+   */
+  include?: Prisma.AttendanceStatusInclude<ExtArgs> | null
+  /**
+   * Filter, which AttendanceStatus to fetch.
+   */
+  where: Prisma.AttendanceStatusWhereUniqueInput
+}
+
+/**
+ * AttendanceStatus findUniqueOrThrow
+ */
+export type AttendanceStatusFindUniqueOrThrowArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Select specific fields to fetch from the AttendanceStatus
+   */
+  select?: Prisma.AttendanceStatusSelect<ExtArgs> | null
+  /**
+   * Omit specific fields from the AttendanceStatus
+   */
+  omit?: Prisma.AttendanceStatusOmit<ExtArgs> | null
+  /**
+   * Choose, which related nodes to fetch as well
+   */
+  include?: Prisma.AttendanceStatusInclude<ExtArgs> | null
+  /**
+   * Filter, which AttendanceStatus to fetch.
+   */
+  where: Prisma.AttendanceStatusWhereUniqueInput
+}
+
+/**
+ * AttendanceStatus findFirst
+ */
+export type AttendanceStatusFindFirstArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Select specific fields to fetch from the AttendanceStatus
+   */
+  select?: Prisma.AttendanceStatusSelect<ExtArgs> | null
+  /**
+   * Omit specific fields from the AttendanceStatus
+   */
+  omit?: Prisma.AttendanceStatusOmit<ExtArgs> | null
+  /**
+   * Choose, which related nodes to fetch as well
+   */
+  include?: Prisma.AttendanceStatusInclude<ExtArgs> | null
+  /**
+   * Filter, which AttendanceStatus to fetch.
+   */
+  where?: Prisma.AttendanceStatusWhereInput
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/sorting Sorting Docs}
+   * 
+   * Determine the order of AttendanceStatuses to fetch.
+   */
+  orderBy?: Prisma.AttendanceStatusOrderByWithRelationInput | Prisma.AttendanceStatusOrderByWithRelationInput[]
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/pagination#cursor-based-pagination Cursor Docs}
+   * 
+   * Sets the position for searching for AttendanceStatuses.
+   */
+  cursor?: Prisma.AttendanceStatusWhereUniqueInput
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/pagination Pagination Docs}
+   * 
+   * Take `±n` AttendanceStatuses from the position of the cursor.
+   */
+  take?: number
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/pagination Pagination Docs}
+   * 
+   * Skip the first `n` AttendanceStatuses.
+   */
+  skip?: number
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/distinct Distinct Docs}
+   * 
+   * Filter by unique combinations of AttendanceStatuses.
+   */
+  distinct?: Prisma.AttendanceStatusScalarFieldEnum | Prisma.AttendanceStatusScalarFieldEnum[]
+}
+
+/**
+ * AttendanceStatus findFirstOrThrow
+ */
+export type AttendanceStatusFindFirstOrThrowArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Select specific fields to fetch from the AttendanceStatus
+   */
+  select?: Prisma.AttendanceStatusSelect<ExtArgs> | null
+  /**
+   * Omit specific fields from the AttendanceStatus
+   */
+  omit?: Prisma.AttendanceStatusOmit<ExtArgs> | null
+  /**
+   * Choose, which related nodes to fetch as well
+   */
+  include?: Prisma.AttendanceStatusInclude<ExtArgs> | null
+  /**
+   * Filter, which AttendanceStatus to fetch.
+   */
+  where?: Prisma.AttendanceStatusWhereInput
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/sorting Sorting Docs}
+   * 
+   * Determine the order of AttendanceStatuses to fetch.
+   */
+  orderBy?: Prisma.AttendanceStatusOrderByWithRelationInput | Prisma.AttendanceStatusOrderByWithRelationInput[]
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/pagination#cursor-based-pagination Cursor Docs}
+   * 
+   * Sets the position for searching for AttendanceStatuses.
+   */
+  cursor?: Prisma.AttendanceStatusWhereUniqueInput
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/pagination Pagination Docs}
+   * 
+   * Take `±n` AttendanceStatuses from the position of the cursor.
+   */
+  take?: number
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/pagination Pagination Docs}
+   * 
+   * Skip the first `n` AttendanceStatuses.
+   */
+  skip?: number
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/distinct Distinct Docs}
+   * 
+   * Filter by unique combinations of AttendanceStatuses.
+   */
+  distinct?: Prisma.AttendanceStatusScalarFieldEnum | Prisma.AttendanceStatusScalarFieldEnum[]
+}
+
+/**
+ * AttendanceStatus findMany
+ */
+export type AttendanceStatusFindManyArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Select specific fields to fetch from the AttendanceStatus
+   */
+  select?: Prisma.AttendanceStatusSelect<ExtArgs> | null
+  /**
+   * Omit specific fields from the AttendanceStatus
+   */
+  omit?: Prisma.AttendanceStatusOmit<ExtArgs> | null
+  /**
+   * Choose, which related nodes to fetch as well
+   */
+  include?: Prisma.AttendanceStatusInclude<ExtArgs> | null
+  /**
+   * Filter, which AttendanceStatuses to fetch.
+   */
+  where?: Prisma.AttendanceStatusWhereInput
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/sorting Sorting Docs}
+   * 
+   * Determine the order of AttendanceStatuses to fetch.
+   */
+  orderBy?: Prisma.AttendanceStatusOrderByWithRelationInput | Prisma.AttendanceStatusOrderByWithRelationInput[]
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/pagination#cursor-based-pagination Cursor Docs}
+   * 
+   * Sets the position for listing AttendanceStatuses.
+   */
+  cursor?: Prisma.AttendanceStatusWhereUniqueInput
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/pagination Pagination Docs}
+   * 
+   * Take `±n` AttendanceStatuses from the position of the cursor.
+   */
+  take?: number
+  /**
+   * {@link https://www.prisma.io/docs/concepts/components/prisma-client/pagination Pagination Docs}
+   * 
+   * Skip the first `n` AttendanceStatuses.
+   */
+  skip?: number
+  distinct?: Prisma.AttendanceStatusScalarFieldEnum | Prisma.AttendanceStatusScalarFieldEnum[]
+}
+
+/**
+ * AttendanceStatus create
+ */
+export type AttendanceStatusCreateArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Select specific fields to fetch from the AttendanceStatus
+   */
+  select?: Prisma.AttendanceStatusSelect<ExtArgs> | null
+  /**
+   * Omit specific fields from the AttendanceStatus
+   */
+  omit?: Prisma.AttendanceStatusOmit<ExtArgs> | null
+  /**
+   * Choose, which related nodes to fetch as well
+   */
+  include?: Prisma.AttendanceStatusInclude<ExtArgs> | null
+  /**
+   * The data needed to create a AttendanceStatus.
+   */
+  data: Prisma.XOR<Prisma.AttendanceStatusCreateInput, Prisma.AttendanceStatusUncheckedCreateInput>
+}
+
+/**
+ * AttendanceStatus createMany
+ */
+export type AttendanceStatusCreateManyArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * The data used to create many AttendanceStatuses.
+   */
+  data: Prisma.AttendanceStatusCreateManyInput | Prisma.AttendanceStatusCreateManyInput[]
+  skipDuplicates?: boolean
+}
+
+/**
+ * AttendanceStatus update
+ */
+export type AttendanceStatusUpdateArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Select specific fields to fetch from the AttendanceStatus
+   */
+  select?: Prisma.AttendanceStatusSelect<ExtArgs> | null
+  /**
+   * Omit specific fields from the AttendanceStatus
+   */
+  omit?: Prisma.AttendanceStatusOmit<ExtArgs> | null
+  /**
+   * Choose, which related nodes to fetch as well
+   */
+  include?: Prisma.AttendanceStatusInclude<ExtArgs> | null
+  /**
+   * The data needed to update a AttendanceStatus.
+   */
+  data: Prisma.XOR<Prisma.AttendanceStatusUpdateInput, Prisma.AttendanceStatusUncheckedUpdateInput>
+  /**
+   * Choose, which AttendanceStatus to update.
+   */
+  where: Prisma.AttendanceStatusWhereUniqueInput
+}
+
+/**
+ * AttendanceStatus updateMany
+ */
+export type AttendanceStatusUpdateManyArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * The data used to update AttendanceStatuses.
+   */
+  data: Prisma.XOR<Prisma.AttendanceStatusUpdateManyMutationInput, Prisma.AttendanceStatusUncheckedUpdateManyInput>
+  /**
+   * Filter which AttendanceStatuses to update
+   */
+  where?: Prisma.AttendanceStatusWhereInput
+  /**
+   * Limit how many AttendanceStatuses to update.
+   */
+  limit?: number
+}
+
+/**
+ * AttendanceStatus upsert
+ */
+export type AttendanceStatusUpsertArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Select specific fields to fetch from the AttendanceStatus
+   */
+  select?: Prisma.AttendanceStatusSelect<ExtArgs> | null
+  /**
+   * Omit specific fields from the AttendanceStatus
+   */
+  omit?: Prisma.AttendanceStatusOmit<ExtArgs> | null
+  /**
+   * Choose, which related nodes to fetch as well
+   */
+  include?: Prisma.AttendanceStatusInclude<ExtArgs> | null
+  /**
+   * The filter to search for the AttendanceStatus to update in case it exists.
+   */
+  where: Prisma.AttendanceStatusWhereUniqueInput
+  /**
+   * In case the AttendanceStatus found by the `where` argument doesn't exist, create a new AttendanceStatus with this data.
+   */
+  create: Prisma.XOR<Prisma.AttendanceStatusCreateInput, Prisma.AttendanceStatusUncheckedCreateInput>
+  /**
+   * In case the AttendanceStatus was found with the provided `where` argument, update it with this data.
+   */
+  update: Prisma.XOR<Prisma.AttendanceStatusUpdateInput, Prisma.AttendanceStatusUncheckedUpdateInput>
+}
+
+/**
+ * AttendanceStatus delete
+ */
+export type AttendanceStatusDeleteArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Select specific fields to fetch from the AttendanceStatus
+   */
+  select?: Prisma.AttendanceStatusSelect<ExtArgs> | null
+  /**
+   * Omit specific fields from the AttendanceStatus
+   */
+  omit?: Prisma.AttendanceStatusOmit<ExtArgs> | null
+  /**
+   * Choose, which related nodes to fetch as well
+   */
+  include?: Prisma.AttendanceStatusInclude<ExtArgs> | null
+  /**
+   * Filter which AttendanceStatus to delete.
+   */
+  where: Prisma.AttendanceStatusWhereUniqueInput
+}
+
+/**
+ * AttendanceStatus deleteMany
+ */
+export type AttendanceStatusDeleteManyArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Filter which AttendanceStatuses to delete
+   */
+  where?: Prisma.AttendanceStatusWhereInput
+  /**
+   * Limit how many AttendanceStatuses to delete.
+   */
+  limit?: number
+}
+
+/**
+ * AttendanceStatus without action
+ */
+export type AttendanceStatusDefaultArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Select specific fields to fetch from the AttendanceStatus
+   */
+  select?: Prisma.AttendanceStatusSelect<ExtArgs> | null
+  /**
+   * Omit specific fields from the AttendanceStatus
+   */
+  omit?: Prisma.AttendanceStatusOmit<ExtArgs> | null
+  /**
+   * Choose, which related nodes to fetch as well
+   */
+  include?: Prisma.AttendanceStatusInclude<ExtArgs> | null
+}
```

</details>

<details>
<summary><code>nest-server/apps/safety-tasks/src/shared/infrastructure/prisma/generated/models/Site.ts</code> · modified · +266 −1 · generated</summary>

```diff
@@ -32,6 +32,7 @@ export type SiteMinAggregateOutputType = {
   address: string | null
   inactive: boolean | null
   siteSettings: string | null
+  autoAttendance: boolean | null
 }
 
 export type SiteMaxAggregateOutputType = {
@@ -42,6 +43,7 @@ export type SiteMaxAggregateOutputType = {
   address: string | null
   inactive: boolean | null
   siteSettings: string | null
+  autoAttendance: boolean | null
 }
 
 export type SiteCountAggregateOutputType = {
@@ -53,6 +55,7 @@ export type SiteCountAggregateOutputType = {
   inactive: number
   siteSettings: number
   safetyTaskRules: number
+  autoAttendance: number
   _all: number
 }
 
@@ -65,6 +68,7 @@ export type SiteMinAggregateInputType = {
   address?: true
   inactive?: true
   siteSettings?: true
+  autoAttendance?: true
 }
 
 export type SiteMaxAggregateInputType = {
@@ -75,6 +79,7 @@ export type SiteMaxAggregateInputType = {
   address?: true
   inactive?: true
   siteSettings?: true
+  autoAttendance?: true
 }
 
 export type SiteCountAggregateInputType = {
@@ -86,6 +91,7 @@ export type SiteCountAggregateInputType = {
   inactive?: true
   siteSettings?: true
   safetyTaskRules?: true
+  autoAttendance?: true
   _all?: true
 }
 
@@ -170,6 +176,7 @@ export type SiteGroupByOutputType = {
   inactive: boolean | null
   siteSettings: string | null
   safetyTaskRules: runtime.JsonValue | null
+  autoAttendance: boolean | null
   _count: SiteCountAggregateOutputType | null
   _min: SiteMinAggregateOutputType | null
   _max: SiteMaxAggregateOutputType | null
@@ -202,6 +209,7 @@ export type SiteWhereInput = {
   inactive?: Prisma.BoolNullableFilter<"Site"> | boolean | null
   siteSettings?: Prisma.StringNullableFilter<"Site"> | string | null
   safetyTaskRules?: Prisma.JsonNullableFilter<"Site">
+  autoAttendance?: Prisma.BoolNullableFilter<"Site"> | boolean | null
   companyEntity?: Prisma.XOR<Prisma.CompanyScalarRelationFilter, Prisma.CompanyWhereInput>
   addressEntity?: Prisma.XOR<Prisma.AddressNullableScalarRelationFilter, Prisma.AddressWhereInput> | null
   managerAssignments?: Prisma.ManagerAssignmentListRelationFilter
@@ -212,6 +220,7 @@ export type SiteWhereInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteListRelationFilter
   employees?: Prisma.SiteWorkActivityStatusListRelationFilter
   permitTypeRules?: Prisma.PermitTypeRuleListRelationFilter
+  attendancesDaily?: Prisma.AttendanceDailyListRelationFilter
 }
 
 export type SiteOrderByWithRelationInput = {
@@ -223,6 +232,7 @@ export type SiteOrderByWithRelationInput = {
   inactive?: Prisma.SortOrderInput | Prisma.SortOrder
   siteSettings?: Prisma.SortOrderInput | Prisma.SortOrder
   safetyTaskRules?: Prisma.SortOrderInput | Prisma.SortOrder
+  autoAttendance?: Prisma.SortOrderInput | Prisma.SortOrder
   companyEntity?: Prisma.CompanyOrderByWithRelationInput
   addressEntity?: Prisma.AddressOrderByWithRelationInput
   managerAssignments?: Prisma.ManagerAssignmentOrderByRelationAggregateInput
@@ -233,6 +243,7 @@ export type SiteOrderByWithRelationInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteOrderByRelationAggregateInput
   employees?: Prisma.SiteWorkActivityStatusOrderByRelationAggregateInput
   permitTypeRules?: Prisma.PermitTypeRuleOrderByRelationAggregateInput
+  attendancesDaily?: Prisma.AttendanceDailyOrderByRelationAggregateInput
   _relevance?: Prisma.SiteOrderByRelevanceInput
 }
 
@@ -248,6 +259,7 @@ export type SiteWhereUniqueInput = Prisma.AtLeast<{
   inactive?: Prisma.BoolNullableFilter<"Site"> | boolean | null
   siteSettings?: Prisma.StringNullableFilter<"Site"> | string | null
   safetyTaskRules?: Prisma.JsonNullableFilter<"Site">
+  autoAttendance?: Prisma.BoolNullableFilter<"Site"> | boolean | null
   companyEntity?: Prisma.XOR<Prisma.CompanyScalarRelationFilter, Prisma.CompanyWhereInput>
   addressEntity?: Prisma.XOR<Prisma.AddressNullableScalarRelationFilter, Prisma.AddressWhereInput> | null
   managerAssignments?: Prisma.ManagerAssignmentListRelationFilter
@@ -258,6 +270,7 @@ export type SiteWhereUniqueInput = Prisma.AtLeast<{
   subcontractorToSites?: Prisma.SubcontractorToSiteListRelationFilter
   employees?: Prisma.SiteWorkActivityStatusListRelationFilter
   permitTypeRules?: Prisma.PermitTypeRuleListRelationFilter
+  attendancesDaily?: Prisma.AttendanceDailyListRelationFilter
 }, "id">
 
 export type SiteOrderByWithAggregationInput = {
@@ -269,6 +282,7 @@ export type SiteOrderByWithAggregationInput = {
   inactive?: Prisma.SortOrderInput | Prisma.SortOrder
   siteSettings?: Prisma.SortOrderInput | Prisma.SortOrder
   safetyTaskRules?: Prisma.SortOrderInput | Prisma.SortOrder
+  autoAttendance?: Prisma.SortOrderInput | Prisma.SortOrder
   _count?: Prisma.SiteCountOrderByAggregateInput
   _max?: Prisma.SiteMaxOrderByAggregateInput
   _min?: Prisma.SiteMinOrderByAggregateInput
@@ -286,6 +300,7 @@ export type SiteScalarWhereWithAggregatesInput = {
   inactive?: Prisma.BoolNullableWithAggregatesFilter<"Site"> | boolean | null
   siteSettings?: Prisma.StringNullableWithAggregatesFilter<"Site"> | string | null
   safetyTaskRules?: Prisma.JsonNullableWithAggregatesFilter<"Site">
+  autoAttendance?: Prisma.BoolNullableWithAggregatesFilter<"Site"> | boolean | null
 }
 
 export type SiteCreateInput = {
@@ -295,6 +310,7 @@ export type SiteCreateInput = {
   inactive?: boolean | null
   siteSettings?: string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
   companyEntity: Prisma.CompanyCreateNestedOneWithoutSitesInput
   addressEntity?: Prisma.AddressCreateNestedOneWithoutSitesInput
   managerAssignments?: Prisma.ManagerAssignmentCreateNestedManyWithoutSiteEntityInput
@@ -305,6 +321,7 @@ export type SiteCreateInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteCreateNestedManyWithoutSiteEntityInput
   employees?: Prisma.SiteWorkActivityStatusCreateNestedManyWithoutSiteEntityInput
   permitTypeRules?: Prisma.PermitTypeRuleCreateNestedManyWithoutSiteEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyCreateNestedManyWithoutSiteEntityInput
 }
 
 export type SiteUncheckedCreateInput = {
@@ -316,6 +333,7 @@ export type SiteUncheckedCreateInput = {
   inactive?: boolean | null
   siteSettings?: string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
   managerAssignments?: Prisma.ManagerAssignmentUncheckedCreateNestedManyWithoutSiteEntityInput
   permits?: Prisma.PermitUncheckedCreateNestedManyWithoutSiteEntityInput
   safetyForms?: Prisma.SafetyFormUncheckedCreateNestedManyWithoutSiteEntityInput
@@ -324,6 +342,7 @@ export type SiteUncheckedCreateInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteUncheckedCreateNestedManyWithoutSiteEntityInput
   employees?: Prisma.SiteWorkActivityStatusUncheckedCreateNestedManyWithoutSiteEntityInput
   permitTypeRules?: Prisma.PermitTypeRuleUncheckedCreateNestedManyWithoutSiteEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedCreateNestedManyWithoutSiteEntityInput
 }
 
 export type SiteUpdateInput = {
@@ -333,6 +352,7 @@ export type SiteUpdateInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   companyEntity?: Prisma.CompanyUpdateOneRequiredWithoutSitesNestedInput
   addressEntity?: Prisma.AddressUpdateOneWithoutSitesNestedInput
   managerAssignments?: Prisma.ManagerAssignmentUpdateManyWithoutSiteEntityNestedInput
@@ -343,6 +363,7 @@ export type SiteUpdateInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteUpdateManyWithoutSiteEntityNestedInput
   employees?: Prisma.SiteWorkActivityStatusUpdateManyWithoutSiteEntityNestedInput
   permitTypeRules?: Prisma.PermitTypeRuleUpdateManyWithoutSiteEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUpdateManyWithoutSiteEntityNestedInput
 }
 
 export type SiteUncheckedUpdateInput = {
@@ -354,6 +375,7 @@ export type SiteUncheckedUpdateInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   managerAssignments?: Prisma.ManagerAssignmentUncheckedUpdateManyWithoutSiteEntityNestedInput
   permits?: Prisma.PermitUncheckedUpdateManyWithoutSiteEntityNestedInput
   safetyForms?: Prisma.SafetyFormUncheckedUpdateManyWithoutSiteEntityNestedInput
@@ -362,6 +384,7 @@ export type SiteUncheckedUpdateInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteUncheckedUpdateManyWithoutSiteEntityNestedInput
   employees?: Prisma.SiteWorkActivityStatusUncheckedUpdateManyWithoutSiteEntityNestedInput
   permitTypeRules?: Prisma.PermitTypeRuleUncheckedUpdateManyWithoutSiteEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedUpdateManyWithoutSiteEntityNestedInput
 }
 
 export type SiteCreateManyInput = {
@@ -373,6 +396,7 @@ export type SiteCreateManyInput = {
   inactive?: boolean | null
   siteSettings?: string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
 }
 
 export type SiteUpdateManyMutationInput = {
@@ -382,6 +406,7 @@ export type SiteUpdateManyMutationInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
 }
 
 export type SiteUncheckedUpdateManyInput = {
@@ -393,6 +418,7 @@ export type SiteUncheckedUpdateManyInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
 }
 
 export type SiteNullableScalarRelationFilter = {
@@ -420,6 +446,7 @@ export type SiteCountOrderByAggregateInput = {
   inactive?: Prisma.SortOrder
   siteSettings?: Prisma.SortOrder
   safetyTaskRules?: Prisma.SortOrder
+  autoAttendance?: Prisma.SortOrder
 }
 
 export type SiteMaxOrderByAggregateInput = {
@@ -430,6 +457,7 @@ export type SiteMaxOrderByAggregateInput = {
   address?: Prisma.SortOrder
   inactive?: Prisma.SortOrder
   siteSettings?: Prisma.SortOrder
+  autoAttendance?: Prisma.SortOrder
 }
 
 export type SiteMinOrderByAggregateInput = {
@@ -440,6 +468,7 @@ export type SiteMinOrderByAggregateInput = {
   address?: Prisma.SortOrder
   inactive?: Prisma.SortOrder
   siteSettings?: Prisma.SortOrder
+  autoAttendance?: Prisma.SortOrder
 }
 
 export type SiteListRelationFilter = {
@@ -482,6 +511,20 @@ export type SiteUpdateOneRequiredWithoutEmployeesNestedInput = {
   update?: Prisma.XOR<Prisma.XOR<Prisma.SiteUpdateToOneWithWhereWithoutEmployeesInput, Prisma.SiteUpdateWithoutEmployeesInput>, Prisma.SiteUncheckedUpdateWithoutEmployeesInput>
 }
 
+export type SiteCreateNestedOneWithoutAttendancesDailyInput = {
+  create?: Prisma.XOR<Prisma.SiteCreateWithoutAttendancesDailyInput, Prisma.SiteUncheckedCreateWithoutAttendancesDailyInput>
+  connectOrCreate?: Prisma.SiteCreateOrConnectWithoutAttendancesDailyInput
+  connect?: Prisma.SiteWhereUniqueInput
+}
+
+export type SiteUpdateOneRequiredWithoutAttendancesDailyNestedInput = {
+  create?: Prisma.XOR<Prisma.SiteCreateWithoutAttendancesDailyInput, Prisma.SiteUncheckedCreateWithoutAttendancesDailyInput>
+  connectOrCreate?: Prisma.SiteCreateOrConnectWithoutAttendancesDailyInput
+  upsert?: Prisma.SiteUpsertWithoutAttendancesDailyInput
+  connect?: Prisma.SiteWhereUniqueInput
+  update?: Prisma.XOR<Prisma.XOR<Prisma.SiteUpdateToOneWithWhereWithoutAttendancesDailyInput, Prisma.SiteUpdateWithoutAttendancesDailyInput>, Prisma.SiteUncheckedUpdateWithoutAttendancesDailyInput>
+}
+
 export type SiteCreateNestedOneWithoutPermitTypeRulesInput = {
   create?: Prisma.XOR<Prisma.SiteCreateWithoutPermitTypeRulesInput, Prisma.SiteUncheckedCreateWithoutPermitTypeRulesInput>
   connectOrCreate?: Prisma.SiteCreateOrConnectWithoutPermitTypeRulesInput
@@ -659,6 +702,7 @@ export type SiteCreateWithoutSafetyTasksInput = {
   inactive?: boolean | null
   siteSettings?: string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
   companyEntity: Prisma.CompanyCreateNestedOneWithoutSitesInput
   addressEntity?: Prisma.AddressCreateNestedOneWithoutSitesInput
   managerAssignments?: Prisma.ManagerAssignmentCreateNestedManyWithoutSiteEntityInput
@@ -668,6 +712,7 @@ export type SiteCreateWithoutSafetyTasksInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteCreateNestedManyWithoutSiteEntityInput
   employees?: Prisma.SiteWorkActivityStatusCreateNestedManyWithoutSiteEntityInput
   permitTypeRules?: Prisma.PermitTypeRuleCreateNestedManyWithoutSiteEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyCreateNestedManyWithoutSiteEntityInput
 }
 
 export type SiteUncheckedCreateWithoutSafetyTasksInput = {
@@ -679,6 +724,7 @@ export type SiteUncheckedCreateWithoutSafetyTasksInput = {
   inactive?: boolean | null
   siteSettings?: string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
   managerAssignments?: Prisma.ManagerAssignmentUncheckedCreateNestedManyWithoutSiteEntityInput
   permits?: Prisma.PermitUncheckedCreateNestedManyWithoutSiteEntityInput
   safetyForms?: Prisma.SafetyFormUncheckedCreateNestedManyWithoutSiteEntityInput
@@ -686,6 +732,7 @@ export type SiteUncheckedCreateWithoutSafetyTasksInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteUncheckedCreateNestedManyWithoutSiteEntityInput
   employees?: Prisma.SiteWorkActivityStatusUncheckedCreateNestedManyWithoutSiteEntityInput
   permitTypeRules?: Prisma.PermitTypeRuleUncheckedCreateNestedManyWithoutSiteEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedCreateNestedManyWithoutSiteEntityInput
 }
 
 export type SiteCreateOrConnectWithoutSafetyTasksInput = {
@@ -711,6 +758,7 @@ export type SiteUpdateWithoutSafetyTasksInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   companyEntity?: Prisma.CompanyUpdateOneRequiredWithoutSitesNestedInput
   addressEntity?: Prisma.AddressUpdateOneWithoutSitesNestedInput
   managerAssignments?: Prisma.ManagerAssignmentUpdateManyWithoutSiteEntityNestedInput
@@ -720,6 +768,7 @@ export type SiteUpdateWithoutSafetyTasksInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteUpdateManyWithoutSiteEntityNestedInput
   employees?: Prisma.SiteWorkActivityStatusUpdateManyWithoutSiteEntityNestedInput
   permitTypeRules?: Prisma.PermitTypeRuleUpdateManyWithoutSiteEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUpdateManyWithoutSiteEntityNestedInput
 }
 
 export type SiteUncheckedUpdateWithoutSafetyTasksInput = {
@@ -731,6 +780,7 @@ export type SiteUncheckedUpdateWithoutSafetyTasksInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   managerAssignments?: Prisma.ManagerAssignmentUncheckedUpdateManyWithoutSiteEntityNestedInput
   permits?: Prisma.PermitUncheckedUpdateManyWithoutSiteEntityNestedInput
   safetyForms?: Prisma.SafetyFormUncheckedUpdateManyWithoutSiteEntityNestedInput
@@ -738,6 +788,7 @@ export type SiteUncheckedUpdateWithoutSafetyTasksInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteUncheckedUpdateManyWithoutSiteEntityNestedInput
   employees?: Prisma.SiteWorkActivityStatusUncheckedUpdateManyWithoutSiteEntityNestedInput
   permitTypeRules?: Prisma.PermitTypeRuleUncheckedUpdateManyWithoutSiteEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedUpdateManyWithoutSiteEntityNestedInput
 }
 
 export type SiteCreateWithoutEmployeesInput = {
@@ -747,6 +798,7 @@ export type SiteCreateWithoutEmployeesInput = {
   inactive?: boolean | null
   siteSettings?: string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
   companyEntity: Prisma.CompanyCreateNestedOneWithoutSitesInput
   addressEntity?: Prisma.AddressCreateNestedOneWithoutSitesInput
   managerAssignments?: Prisma.ManagerAssignmentCreateNestedManyWithoutSiteEntityInput
@@ -756,6 +808,7 @@ export type SiteCreateWithoutEmployeesInput = {
   safetyTasks?: Prisma.SafetyTaskCreateNestedManyWithoutSiteEntityInput
   subcontractorToSites?: Prisma.SubcontractorToSiteCreateNestedManyWithoutSiteEntityInput
   permitTypeRules?: Prisma.PermitTypeRuleCreateNestedManyWithoutSiteEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyCreateNestedManyWithoutSiteEntityInput
 }
 
 export type SiteUncheckedCreateWithoutEmployeesInput = {
@@ -767,6 +820,7 @@ export type SiteUncheckedCreateWithoutEmployeesInput = {
   inactive?: boolean | null
   siteSettings?: string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
   managerAssignments?: Prisma.ManagerAssignmentUncheckedCreateNestedManyWithoutSiteEntityInput
   permits?: Prisma.PermitUncheckedCreateNestedManyWithoutSiteEntityInput
   safetyForms?: Prisma.SafetyFormUncheckedCreateNestedManyWithoutSiteEntityInput
@@ -774,6 +828,7 @@ export type SiteUncheckedCreateWithoutEmployeesInput = {
   safetyTasks?: Prisma.SafetyTaskUncheckedCreateNestedManyWithoutSiteEntityInput
   subcontractorToSites?: Prisma.SubcontractorToSiteUncheckedCreateNestedManyWithoutSiteEntityInput
   permitTypeRules?: Prisma.PermitTypeRuleUncheckedCreateNestedManyWithoutSiteEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedCreateNestedManyWithoutSiteEntityInput
 }
 
 export type SiteCreateOrConnectWithoutEmployeesInput = {
@@ -799,6 +854,7 @@ export type SiteUpdateWithoutEmployeesInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   companyEntity?: Prisma.CompanyUpdateOneRequiredWithoutSitesNestedInput
   addressEntity?: Prisma.AddressUpdateOneWithoutSitesNestedInput
   managerAssignments?: Prisma.ManagerAssignmentUpdateManyWithoutSiteEntityNestedInput
@@ -808,6 +864,7 @@ export type SiteUpdateWithoutEmployeesInput = {
   safetyTasks?: Prisma.SafetyTaskUpdateManyWithoutSiteEntityNestedInput
   subcontractorToSites?: Prisma.SubcontractorToSiteUpdateManyWithoutSiteEntityNestedInput
   permitTypeRules?: Prisma.PermitTypeRuleUpdateManyWithoutSiteEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUpdateManyWithoutSiteEntityNestedInput
 }
 
 export type SiteUncheckedUpdateWithoutEmployeesInput = {
@@ -819,6 +876,7 @@ export type SiteUncheckedUpdateWithoutEmployeesInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   managerAssignments?: Prisma.ManagerAssignmentUncheckedUpdateManyWithoutSiteEntityNestedInput
   permits?: Prisma.PermitUncheckedUpdateManyWithoutSiteEntityNestedInput
   safetyForms?: Prisma.SafetyFormUncheckedUpdateManyWithoutSiteEntityNestedInput
@@ -826,6 +884,103 @@ export type SiteUncheckedUpdateWithoutEmployeesInput = {
   safetyTasks?: Prisma.SafetyTaskUncheckedUpdateManyWithoutSiteEntityNestedInput
   subcontractorToSites?: Prisma.SubcontractorToSiteUncheckedUpdateManyWithoutSiteEntityNestedInput
   permitTypeRules?: Prisma.PermitTypeRuleUncheckedUpdateManyWithoutSiteEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedUpdateManyWithoutSiteEntityNestedInput
+}
+
+export type SiteCreateWithoutAttendancesDailyInput = {
+  id?: string
+  name: string
+  timezone: string
+  inactive?: boolean | null
+  siteSettings?: string | null
+  safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
+  companyEntity: Prisma.CompanyCreateNestedOneWithoutSitesInput
+  addressEntity?: Prisma.AddressCreateNestedOneWithoutSitesInput
+  managerAssignments?: Prisma.ManagerAssignmentCreateNestedManyWithoutSiteEntityInput
+  permits?: Prisma.PermitCreateNestedManyWithoutSiteEntityInput
+  safetyForms?: Prisma.SafetyFormCreateNestedManyWithoutSiteEntityInput
+  workIncidents?: Prisma.WorkIncidentCreateNestedManyWithoutSiteEntityInput
+  safetyTasks?: Prisma.SafetyTaskCreateNestedManyWithoutSiteEntityInput
+  subcontractorToSites?: Prisma.SubcontractorToSiteCreateNestedManyWithoutSiteEntityInput
+  employees?: Prisma.SiteWorkActivityStatusCreateNestedManyWithoutSiteEntityInput
+  permitTypeRules?: Prisma.PermitTypeRuleCreateNestedManyWithoutSiteEntityInput
+}
+
+export type SiteUncheckedCreateWithoutAttendancesDailyInput = {
+  id?: string
+  name: string
+  timezone: string
+  ownerCompany: string
+  address?: string | null
+  inactive?: boolean | null
+  siteSettings?: string | null
+  safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
+  managerAssignments?: Prisma.ManagerAssignmentUncheckedCreateNestedManyWithoutSiteEntityInput
+  permits?: Prisma.PermitUncheckedCreateNestedManyWithoutSiteEntityInput
+  safetyForms?: Prisma.SafetyFormUncheckedCreateNestedManyWithoutSiteEntityInput
+  workIncidents?: Prisma.WorkIncidentUncheckedCreateNestedManyWithoutSiteEntityInput
+  safetyTasks?: Prisma.SafetyTaskUncheckedCreateNestedManyWithoutSiteEntityInput
+  subcontractorToSites?: Prisma.SubcontractorToSiteUncheckedCreateNestedManyWithoutSiteEntityInput
+  employees?: Prisma.SiteWorkActivityStatusUncheckedCreateNestedManyWithoutSiteEntityInput
+  permitTypeRules?: Prisma.PermitTypeRuleUncheckedCreateNestedManyWithoutSiteEntityInput
+}
+
+export type SiteCreateOrConnectWithoutAttendancesDailyInput = {
+  where: Prisma.SiteWhereUniqueInput
+  create: Prisma.XOR<Prisma.SiteCreateWithoutAttendancesDailyInput, Prisma.SiteUncheckedCreateWithoutAttendancesDailyInput>
+}
+
+export type SiteUpsertWithoutAttendancesDailyInput = {
+  update: Prisma.XOR<Prisma.SiteUpdateWithoutAttendancesDailyInput, Prisma.SiteUncheckedUpdateWithoutAttendancesDailyInput>
+  create: Prisma.XOR<Prisma.SiteCreateWithoutAttendancesDailyInput, Prisma.SiteUncheckedCreateWithoutAttendancesDailyInput>
+  where?: Prisma.SiteWhereInput
+}
+
+export type SiteUpdateToOneWithWhereWithoutAttendancesDailyInput = {
+  where?: Prisma.SiteWhereInput
+  data: Prisma.XOR<Prisma.SiteUpdateWithoutAttendancesDailyInput, Prisma.SiteUncheckedUpdateWithoutAttendancesDailyInput>
+}
+
+export type SiteUpdateWithoutAttendancesDailyInput = {
+  id?: Prisma.StringFieldUpdateOperationsInput | string
+  name?: Prisma.StringFieldUpdateOperationsInput | string
+  timezone?: Prisma.StringFieldUpdateOperationsInput | string
+  inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
+  siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+  safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
+  companyEntity?: Prisma.CompanyUpdateOneRequiredWithoutSitesNestedInput
+  addressEntity?: Prisma.AddressUpdateOneWithoutSitesNestedInput
+  managerAssignments?: Prisma.ManagerAssignmentUpdateManyWithoutSiteEntityNestedInput
+  permits?: Prisma.PermitUpdateManyWithoutSiteEntityNestedInput
+  safetyForms?: Prisma.SafetyFormUpdateManyWithoutSiteEntityNestedInput
+  workIncidents?: Prisma.WorkIncidentUpdateManyWithoutSiteEntityNestedInput
+  safetyTasks?: Prisma.SafetyTaskUpdateManyWithoutSiteEntityNestedInput
+  subcontractorToSites?: Prisma.SubcontractorToSiteUpdateManyWithoutSiteEntityNestedInput
+  employees?: Prisma.SiteWorkActivityStatusUpdateManyWithoutSiteEntityNestedInput
+  permitTypeRules?: Prisma.PermitTypeRuleUpdateManyWithoutSiteEntityNestedInput
+}
+
+export type SiteUncheckedUpdateWithoutAttendancesDailyInput = {
+  id?: Prisma.StringFieldUpdateOperationsInput | string
+  name?: Prisma.StringFieldUpdateOperationsInput | string
+  timezone?: Prisma.StringFieldUpdateOperationsInput | string
+  ownerCompany?: Prisma.StringFieldUpdateOperationsInput | string
+  address?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+  inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
+  siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+  safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
+  managerAssignments?: Prisma.ManagerAssignmentUncheckedUpdateManyWithoutSiteEntityNestedInput
+  permits?: Prisma.PermitUncheckedUpdateManyWithoutSiteEntityNestedInput
+  safetyForms?: Prisma.SafetyFormUncheckedUpdateManyWithoutSiteEntityNestedInput
+  workIncidents?: Prisma.WorkIncidentUncheckedUpdateManyWithoutSiteEntityNestedInput
+  safetyTasks?: Prisma.SafetyTaskUncheckedUpdateManyWithoutSiteEntityNestedInput
+  subcontractorToSites?: Prisma.SubcontractorToSiteUncheckedUpdateManyWithoutSiteEntityNestedInput
+  employees?: Prisma.SiteWorkActivityStatusUncheckedUpdateManyWithoutSiteEntityNestedInput
+  permitTypeRules?: Prisma.PermitTypeRuleUncheckedUpdateManyWithoutSiteEntityNestedInput
 }
 
 export type SiteCreateWithoutPermitTypeRulesInput = {
@@ -835,6 +990,7 @@ export type SiteCreateWithoutPermitTypeRulesInput = {
   inactive?: boolean | null
   siteSettings?: string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
   companyEntity: Prisma.CompanyCreateNestedOneWithoutSitesInput
   addressEntity?: Prisma.AddressCreateNestedOneWithoutSitesInput
   managerAssignments?: Prisma.ManagerAssignmentCreateNestedManyWithoutSiteEntityInput
@@ -844,6 +1000,7 @@ export type SiteCreateWithoutPermitTypeRulesInput = {
   safetyTasks?: Prisma.SafetyTaskCreateNestedManyWithoutSiteEntityInput
   subcontractorToSites?: Prisma.SubcontractorToSiteCreateNestedManyWithoutSiteEntityInput
   employees?: Prisma.SiteWorkActivityStatusCreateNestedManyWithoutSiteEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyCreateNestedManyWithoutSiteEntityInput
 }
 
 export type SiteUncheckedCreateWithoutPermitTypeRulesInput = {
@@ -855,6 +1012,7 @@ export type SiteUncheckedCreateWithoutPermitTypeRulesInput = {
   inactive?: boolean | null
   siteSettings?: string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
   managerAssignments?: Prisma.ManagerAssignmentUncheckedCreateNestedManyWithoutSiteEntityInput
   permits?: Prisma.PermitUncheckedCreateNestedManyWithoutSiteEntityInput
   safetyForms?: Prisma.SafetyFormUncheckedCreateNestedManyWithoutSiteEntityInput
@@ -862,6 +1020,7 @@ export type SiteUncheckedCreateWithoutPermitTypeRulesInput = {
   safetyTasks?: Prisma.SafetyTaskUncheckedCreateNestedManyWithoutSiteEntityInput
   subcontractorToSites?: Prisma.SubcontractorToSiteUncheckedCreateNestedManyWithoutSiteEntityInput
   employees?: Prisma.SiteWorkActivityStatusUncheckedCreateNestedManyWithoutSiteEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedCreateNestedManyWithoutSiteEntityInput
 }
 
 export type SiteCreateOrConnectWithoutPermitTypeRulesInput = {
@@ -887,6 +1046,7 @@ export type SiteUpdateWithoutPermitTypeRulesInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   companyEntity?: Prisma.CompanyUpdateOneRequiredWithoutSitesNestedInput
   addressEntity?: Prisma.AddressUpdateOneWithoutSitesNestedInput
   managerAssignments?: Prisma.ManagerAssignmentUpdateManyWithoutSiteEntityNestedInput
@@ -896,6 +1056,7 @@ export type SiteUpdateWithoutPermitTypeRulesInput = {
   safetyTasks?: Prisma.SafetyTaskUpdateManyWithoutSiteEntityNestedInput
   subcontractorToSites?: Prisma.SubcontractorToSiteUpdateManyWithoutSiteEntityNestedInput
   employees?: Prisma.SiteWorkActivityStatusUpdateManyWithoutSiteEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUpdateManyWithoutSiteEntityNestedInput
 }
 
 export type SiteUncheckedUpdateWithoutPermitTypeRulesInput = {
@@ -907,6 +1068,7 @@ export type SiteUncheckedUpdateWithoutPermitTypeRulesInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   managerAssignments?: Prisma.ManagerAssignmentUncheckedUpdateManyWithoutSiteEntityNestedInput
   permits?: Prisma.PermitUncheckedUpdateManyWithoutSiteEntityNestedInput
   safetyForms?: Prisma.SafetyFormUncheckedUpdateManyWithoutSiteEntityNestedInput
@@ -914,6 +1076,7 @@ export type SiteUncheckedUpdateWithoutPermitTypeRulesInput = {
   safetyTasks?: Prisma.SafetyTaskUncheckedUpdateManyWithoutSiteEntityNestedInput
   subcontractorToSites?: Prisma.SubcontractorToSiteUncheckedUpdateManyWithoutSiteEntityNestedInput
   employees?: Prisma.SiteWorkActivityStatusUncheckedUpdateManyWithoutSiteEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedUpdateManyWithoutSiteEntityNestedInput
 }
 
 export type SiteCreateWithoutPermitsInput = {
@@ -923,6 +1086,7 @@ export type SiteCreateWithoutPermitsInput = {
   inactive?: boolean | null
   siteSettings?: string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
   companyEntity: Prisma.CompanyCreateNestedOneWithoutSitesInput
   addressEntity?: Prisma.AddressCreateNestedOneWithoutSitesInput
   managerAssignments?: Prisma.ManagerAssignmentCreateNestedManyWithoutSiteEntityInput
@@ -932,6 +1096,7 @@ export type SiteCreateWithoutPermitsInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteCreateNestedManyWithoutSiteEntityInput
   employees?: Prisma.SiteWorkActivityStatusCreateNestedManyWithoutSiteEntityInput
   permitTypeRules?: Prisma.PermitTypeRuleCreateNestedManyWithoutSiteEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyCreateNestedManyWithoutSiteEntityInput
 }
 
 export type SiteUncheckedCreateWithoutPermitsInput = {
@@ -943,6 +1108,7 @@ export type SiteUncheckedCreateWithoutPermitsInput = {
   inactive?: boolean | null
   siteSettings?: string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
   managerAssignments?: Prisma.ManagerAssignmentUncheckedCreateNestedManyWithoutSiteEntityInput
   safetyForms?: Prisma.SafetyFormUncheckedCreateNestedManyWithoutSiteEntityInput
   workIncidents?: Prisma.WorkIncidentUncheckedCreateNestedManyWithoutSiteEntityInput
@@ -950,6 +1116,7 @@ export type SiteUncheckedCreateWithoutPermitsInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteUncheckedCreateNestedManyWithoutSiteEntityInput
   employees?: Prisma.SiteWorkActivityStatusUncheckedCreateNestedManyWithoutSiteEntityInput
   permitTypeRules?: Prisma.PermitTypeRuleUncheckedCreateNestedManyWithoutSiteEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedCreateNestedManyWithoutSiteEntityInput
 }
 
 export type SiteCreateOrConnectWithoutPermitsInput = {
@@ -975,6 +1142,7 @@ export type SiteUpdateWithoutPermitsInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   companyEntity?: Prisma.CompanyUpdateOneRequiredWithoutSitesNestedInput
   addressEntity?: Prisma.AddressUpdateOneWithoutSitesNestedInput
   managerAssignments?: Prisma.ManagerAssignmentUpdateManyWithoutSiteEntityNestedInput
@@ -984,6 +1152,7 @@ export type SiteUpdateWithoutPermitsInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteUpdateManyWithoutSiteEntityNestedInput
   employees?: Prisma.SiteWorkActivityStatusUpdateManyWithoutSiteEntityNestedInput
   permitTypeRules?: Prisma.PermitTypeRuleUpdateManyWithoutSiteEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUpdateManyWithoutSiteEntityNestedInput
 }
 
 export type SiteUncheckedUpdateWithoutPermitsInput = {
@@ -995,6 +1164,7 @@ export type SiteUncheckedUpdateWithoutPermitsInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   managerAssignments?: Prisma.ManagerAssignmentUncheckedUpdateManyWithoutSiteEntityNestedInput
   safetyForms?: Prisma.SafetyFormUncheckedUpdateManyWithoutSiteEntityNestedInput
   workIncidents?: Prisma.WorkIncidentUncheckedUpdateManyWithoutSiteEntityNestedInput
@@ -1002,6 +1172,7 @@ export type SiteUncheckedUpdateWithoutPermitsInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteUncheckedUpdateManyWithoutSiteEntityNestedInput
   employees?: Prisma.SiteWorkActivityStatusUncheckedUpdateManyWithoutSiteEntityNestedInput
   permitTypeRules?: Prisma.PermitTypeRuleUncheckedUpdateManyWithoutSiteEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedUpdateManyWithoutSiteEntityNestedInput
 }
 
 export type SiteCreateWithoutSafetyFormsInput = {
@@ -1011,6 +1182,7 @@ export type SiteCreateWithoutSafetyFormsInput = {
   inactive?: boolean | null
   siteSettings?: string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
   companyEntity: Prisma.CompanyCreateNestedOneWithoutSitesInput
   addressEntity?: Prisma.AddressCreateNestedOneWithoutSitesInput
   managerAssignments?: Prisma.ManagerAssignmentCreateNestedManyWithoutSiteEntityInput
@@ -1020,6 +1192,7 @@ export type SiteCreateWithoutSafetyFormsInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteCreateNestedManyWithoutSiteEntityInput
   employees?: Prisma.SiteWorkActivityStatusCreateNestedManyWithoutSiteEntityInput
   permitTypeRules?: Prisma.PermitTypeRuleCreateNestedManyWithoutSiteEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyCreateNestedManyWithoutSiteEntityInput
 }
 
 export type SiteUncheckedCreateWithoutSafetyFormsInput = {
@@ -1031,6 +1204,7 @@ export type SiteUncheckedCreateWithoutSafetyFormsInput = {
   inactive?: boolean | null
   siteSettings?: string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
   managerAssignments?: Prisma.ManagerAssignmentUncheckedCreateNestedManyWithoutSiteEntityInput
   permits?: Prisma.PermitUncheckedCreateNestedManyWithoutSiteEntityInput
   workIncidents?: Prisma.WorkIncidentUncheckedCreateNestedManyWithoutSiteEntityInput
@@ -1038,6 +1212,7 @@ export type SiteUncheckedCreateWithoutSafetyFormsInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteUncheckedCreateNestedManyWithoutSiteEntityInput
   employees?: Prisma.SiteWorkActivityStatusUncheckedCreateNestedManyWithoutSiteEntityInput
   permitTypeRules?: Prisma.PermitTypeRuleUncheckedCreateNestedManyWithoutSiteEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedCreateNestedManyWithoutSiteEntityInput
 }
 
 export type SiteCreateOrConnectWithoutSafetyFormsInput = {
@@ -1063,6 +1238,7 @@ export type SiteUpdateWithoutSafetyFormsInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   companyEntity?: Prisma.CompanyUpdateOneRequiredWithoutSitesNestedInput
   addressEntity?: Prisma.AddressUpdateOneWithoutSitesNestedInput
   managerAssignments?: Prisma.ManagerAssignmentUpdateManyWithoutSiteEntityNestedInput
@@ -1072,6 +1248,7 @@ export type SiteUpdateWithoutSafetyFormsInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteUpdateManyWithoutSiteEntityNestedInput
   employees?: Prisma.SiteWorkActivityStatusUpdateManyWithoutSiteEntityNestedInput
   permitTypeRules?: Prisma.PermitTypeRuleUpdateManyWithoutSiteEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUpdateManyWithoutSiteEntityNestedInput
 }
 
 export type SiteUncheckedUpdateWithoutSafetyFormsInput = {
@@ -1083,6 +1260,7 @@ export type SiteUncheckedUpdateWithoutSafetyFormsInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   managerAssignments?: Prisma.ManagerAssignmentUncheckedUpdateManyWithoutSiteEntityNestedInput
   permits?: Prisma.PermitUncheckedUpdateManyWithoutSiteEntityNestedInput
   workIncidents?: Prisma.WorkIncidentUncheckedUpdateManyWithoutSiteEntityNestedInput
@@ -1090,6 +1268,7 @@ export type SiteUncheckedUpdateWithoutSafetyFormsInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteUncheckedUpdateManyWithoutSiteEntityNestedInput
   employees?: Prisma.SiteWorkActivityStatusUncheckedUpdateManyWithoutSiteEntityNestedInput
   permitTypeRules?: Prisma.PermitTypeRuleUncheckedUpdateManyWithoutSiteEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedUpdateManyWithoutSiteEntityNestedInput
 }
 
 export type SiteCreateWithoutWorkIncidentsInput = {
@@ -1099,6 +1278,7 @@ export type SiteCreateWithoutWorkIncidentsInput = {
   inactive?: boolean | null
   siteSettings?: string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
   companyEntity: Prisma.CompanyCreateNestedOneWithoutSitesInput
   addressEntity?: Prisma.AddressCreateNestedOneWithoutSitesInput
   managerAssignments?: Prisma.ManagerAssignmentCreateNestedManyWithoutSiteEntityInput
@@ -1108,6 +1288,7 @@ export type SiteCreateWithoutWorkIncidentsInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteCreateNestedManyWithoutSiteEntityInput
   employees?: Prisma.SiteWorkActivityStatusCreateNestedManyWithoutSiteEntityInput
   permitTypeRules?: Prisma.PermitTypeRuleCreateNestedManyWithoutSiteEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyCreateNestedManyWithoutSiteEntityInput
 }
 
 export type SiteUncheckedCreateWithoutWorkIncidentsInput = {
@@ -1119,6 +1300,7 @@ export type SiteUncheckedCreateWithoutWorkIncidentsInput = {
   inactive?: boolean | null
   siteSettings?: string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
   managerAssignments?: Prisma.ManagerAssignmentUncheckedCreateNestedManyWithoutSiteEntityInput
   permits?: Prisma.PermitUncheckedCreateNestedManyWithoutSiteEntityInput
   safetyForms?: Prisma.SafetyFormUncheckedCreateNestedManyWithoutSiteEntityInput
@@ -1126,6 +1308,7 @@ export type SiteUncheckedCreateWithoutWorkIncidentsInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteUncheckedCreateNestedManyWithoutSiteEntityInput
   employees?: Prisma.SiteWorkActivityStatusUncheckedCreateNestedManyWithoutSiteEntityInput
   permitTypeRules?: Prisma.PermitTypeRuleUncheckedCreateNestedManyWithoutSiteEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedCreateNestedManyWithoutSiteEntityInput
 }
 
 export type SiteCreateOrConnectWithoutWorkIncidentsInput = {
@@ -1151,6 +1334,7 @@ export type SiteUpdateWithoutWorkIncidentsInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   companyEntity?: Prisma.CompanyUpdateOneRequiredWithoutSitesNestedInput
   addressEntity?: Prisma.AddressUpdateOneWithoutSitesNestedInput
   managerAssignments?: Prisma.ManagerAssignmentUpdateManyWithoutSiteEntityNestedInput
@@ -1160,6 +1344,7 @@ export type SiteUpdateWithoutWorkIncidentsInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteUpdateManyWithoutSiteEntityNestedInput
   employees?: Prisma.SiteWorkActivityStatusUpdateManyWithoutSiteEntityNestedInput
   permitTypeRules?: Prisma.PermitTypeRuleUpdateManyWithoutSiteEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUpdateManyWithoutSiteEntityNestedInput
 }
 
 export type SiteUncheckedUpdateWithoutWorkIncidentsInput = {
@@ -1171,6 +1356,7 @@ export type SiteUncheckedUpdateWithoutWorkIncidentsInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   managerAssignments?: Prisma.ManagerAssignmentUncheckedUpdateManyWithoutSiteEntityNestedInput
   permits?: Prisma.PermitUncheckedUpdateManyWithoutSiteEntityNestedInput
   safetyForms?: Prisma.SafetyFormUncheckedUpdateManyWithoutSiteEntityNestedInput
@@ -1178,6 +1364,7 @@ export type SiteUncheckedUpdateWithoutWorkIncidentsInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteUncheckedUpdateManyWithoutSiteEntityNestedInput
   employees?: Prisma.SiteWorkActivityStatusUncheckedUpdateManyWithoutSiteEntityNestedInput
   permitTypeRules?: Prisma.PermitTypeRuleUncheckedUpdateManyWithoutSiteEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedUpdateManyWithoutSiteEntityNestedInput
 }
 
 export type SiteCreateWithoutCompanyEntityInput = {
@@ -1187,6 +1374,7 @@ export type SiteCreateWithoutCompanyEntityInput = {
   inactive?: boolean | null
   siteSettings?: string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
   addressEntity?: Prisma.AddressCreateNestedOneWithoutSitesInput
   managerAssignments?: Prisma.ManagerAssignmentCreateNestedManyWithoutSiteEntityInput
   permits?: Prisma.PermitCreateNestedManyWithoutSiteEntityInput
@@ -1196,6 +1384,7 @@ export type SiteCreateWithoutCompanyEntityInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteCreateNestedManyWithoutSiteEntityInput
   employees?: Prisma.SiteWorkActivityStatusCreateNestedManyWithoutSiteEntityInput
   permitTypeRules?: Prisma.PermitTypeRuleCreateNestedManyWithoutSiteEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyCreateNestedManyWithoutSiteEntityInput
 }
 
 export type SiteUncheckedCreateWithoutCompanyEntityInput = {
@@ -1206,6 +1395,7 @@ export type SiteUncheckedCreateWithoutCompanyEntityInput = {
   inactive?: boolean | null
   siteSettings?: string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
   managerAssignments?: Prisma.ManagerAssignmentUncheckedCreateNestedManyWithoutSiteEntityInput
   permits?: Prisma.PermitUncheckedCreateNestedManyWithoutSiteEntityInput
   safetyForms?: Prisma.SafetyFormUncheckedCreateNestedManyWithoutSiteEntityInput
@@ -1214,6 +1404,7 @@ export type SiteUncheckedCreateWithoutCompanyEntityInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteUncheckedCreateNestedManyWithoutSiteEntityInput
   employees?: Prisma.SiteWorkActivityStatusUncheckedCreateNestedManyWithoutSiteEntityInput
   permitTypeRules?: Prisma.PermitTypeRuleUncheckedCreateNestedManyWithoutSiteEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedCreateNestedManyWithoutSiteEntityInput
 }
 
 export type SiteCreateOrConnectWithoutCompanyEntityInput = {
@@ -1254,6 +1445,7 @@ export type SiteScalarWhereInput = {
   inactive?: Prisma.BoolNullableFilter<"Site"> | boolean | null
   siteSettings?: Prisma.StringNullableFilter<"Site"> | string | null
   safetyTaskRules?: Prisma.JsonNullableFilter<"Site">
+  autoAttendance?: Prisma.BoolNullableFilter<"Site"> | boolean | null
 }
 
 export type SiteCreateWithoutAddressEntityInput = {
@@ -1263,6 +1455,7 @@ export type SiteCreateWithoutAddressEntityInput = {
   inactive?: boolean | null
   siteSettings?: string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
   companyEntity: Prisma.CompanyCreateNestedOneWithoutSitesInput
   managerAssignments?: Prisma.ManagerAssignmentCreateNestedManyWithoutSiteEntityInput
   permits?: Prisma.PermitCreateNestedManyWithoutSiteEntityInput
@@ -1272,6 +1465,7 @@ export type SiteCreateWithoutAddressEntityInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteCreateNestedManyWithoutSiteEntityInput
   employees?: Prisma.SiteWorkActivityStatusCreateNestedManyWithoutSiteEntityInput
   permitTypeRules?: Prisma.PermitTypeRuleCreateNestedManyWithoutSiteEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyCreateNestedManyWithoutSiteEntityInput
 }
 
 export type SiteUncheckedCreateWithoutAddressEntityInput = {
@@ -1282,6 +1476,7 @@ export type SiteUncheckedCreateWithoutAddressEntityInput = {
   inactive?: boolean | null
   siteSettings?: string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
   managerAssignments?: Prisma.ManagerAssignmentUncheckedCreateNestedManyWithoutSiteEntityInput
   permits?: Prisma.PermitUncheckedCreateNestedManyWithoutSiteEntityInput
   safetyForms?: Prisma.SafetyFormUncheckedCreateNestedManyWithoutSiteEntityInput
@@ -1290,6 +1485,7 @@ export type SiteUncheckedCreateWithoutAddressEntityInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteUncheckedCreateNestedManyWithoutSiteEntityInput
   employees?: Prisma.SiteWorkActivityStatusUncheckedCreateNestedManyWithoutSiteEntityInput
   permitTypeRules?: Prisma.PermitTypeRuleUncheckedCreateNestedManyWithoutSiteEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedCreateNestedManyWithoutSiteEntityInput
 }
 
 export type SiteCreateOrConnectWithoutAddressEntityInput = {
@@ -1325,6 +1521,7 @@ export type SiteCreateWithoutSubcontractorToSitesInput = {
   inactive?: boolean | null
   siteSettings?: string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
   companyEntity: Prisma.CompanyCreateNestedOneWithoutSitesInput
   addressEntity?: Prisma.AddressCreateNestedOneWithoutSitesInput
   managerAssignments?: Prisma.ManagerAssignmentCreateNestedManyWithoutSiteEntityInput
@@ -1334,6 +1531,7 @@ export type SiteCreateWithoutSubcontractorToSitesInput = {
   safetyTasks?: Prisma.SafetyTaskCreateNestedManyWithoutSiteEntityInput
   employees?: Prisma.SiteWorkActivityStatusCreateNestedManyWithoutSiteEntityInput
   permitTypeRules?: Prisma.PermitTypeRuleCreateNestedManyWithoutSiteEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyCreateNestedManyWithoutSiteEntityInput
 }
 
 export type SiteUncheckedCreateWithoutSubcontractorToSitesInput = {
@@ -1345,6 +1543,7 @@ export type SiteUncheckedCreateWithoutSubcontractorToSitesInput = {
   inactive?: boolean | null
   siteSettings?: string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
   managerAssignments?: Prisma.ManagerAssignmentUncheckedCreateNestedManyWithoutSiteEntityInput
   permits?: Prisma.PermitUncheckedCreateNestedManyWithoutSiteEntityInput
   safetyForms?: Prisma.SafetyFormUncheckedCreateNestedManyWithoutSiteEntityInput
@@ -1352,6 +1551,7 @@ export type SiteUncheckedCreateWithoutSubcontractorToSitesInput = {
   safetyTasks?: Prisma.SafetyTaskUncheckedCreateNestedManyWithoutSiteEntityInput
   employees?: Prisma.SiteWorkActivityStatusUncheckedCreateNestedManyWithoutSiteEntityInput
   permitTypeRules?: Prisma.PermitTypeRuleUncheckedCreateNestedManyWithoutSiteEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedCreateNestedManyWithoutSiteEntityInput
 }
 
 export type SiteCreateOrConnectWithoutSubcontractorToSitesInput = {
@@ -1377,6 +1577,7 @@ export type SiteUpdateWithoutSubcontractorToSitesInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   companyEntity?: Prisma.CompanyUpdateOneRequiredWithoutSitesNestedInput
   addressEntity?: Prisma.AddressUpdateOneWithoutSitesNestedInput
   managerAssignments?: Prisma.ManagerAssignmentUpdateManyWithoutSiteEntityNestedInput
@@ -1386,6 +1587,7 @@ export type SiteUpdateWithoutSubcontractorToSitesInput = {
   safetyTasks?: Prisma.SafetyTaskUpdateManyWithoutSiteEntityNestedInput
   employees?: Prisma.SiteWorkActivityStatusUpdateManyWithoutSiteEntityNestedInput
   permitTypeRules?: Prisma.PermitTypeRuleUpdateManyWithoutSiteEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUpdateManyWithoutSiteEntityNestedInput
 }
 
 export type SiteUncheckedUpdateWithoutSubcontractorToSitesInput = {
@@ -1397,6 +1599,7 @@ export type SiteUncheckedUpdateWithoutSubcontractorToSitesInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   managerAssignments?: Prisma.ManagerAssignmentUncheckedUpdateManyWithoutSiteEntityNestedInput
   permits?: Prisma.PermitUncheckedUpdateManyWithoutSiteEntityNestedInput
   safetyForms?: Prisma.SafetyFormUncheckedUpdateManyWithoutSiteEntityNestedInput
@@ -1404,6 +1607,7 @@ export type SiteUncheckedUpdateWithoutSubcontractorToSitesInput = {
   safetyTasks?: Prisma.SafetyTaskUncheckedUpdateManyWithoutSiteEntityNestedInput
   employees?: Prisma.SiteWorkActivityStatusUncheckedUpdateManyWithoutSiteEntityNestedInput
   permitTypeRules?: Prisma.PermitTypeRuleUncheckedUpdateManyWithoutSiteEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedUpdateManyWithoutSiteEntityNestedInput
 }
 
 export type SiteCreateWithoutManagerAssignmentsInput = {
@@ -1413,6 +1617,7 @@ export type SiteCreateWithoutManagerAssignmentsInput = {
   inactive?: boolean | null
   siteSettings?: string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
   companyEntity: Prisma.CompanyCreateNestedOneWithoutSitesInput
   addressEntity?: Prisma.AddressCreateNestedOneWithoutSitesInput
   permits?: Prisma.PermitCreateNestedManyWithoutSiteEntityInput
@@ -1422,6 +1627,7 @@ export type SiteCreateWithoutManagerAssignmentsInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteCreateNestedManyWithoutSiteEntityInput
   employees?: Prisma.SiteWorkActivityStatusCreateNestedManyWithoutSiteEntityInput
   permitTypeRules?: Prisma.PermitTypeRuleCreateNestedManyWithoutSiteEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyCreateNestedManyWithoutSiteEntityInput
 }
 
 export type SiteUncheckedCreateWithoutManagerAssignmentsInput = {
@@ -1433,6 +1639,7 @@ export type SiteUncheckedCreateWithoutManagerAssignmentsInput = {
   inactive?: boolean | null
   siteSettings?: string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
   permits?: Prisma.PermitUncheckedCreateNestedManyWithoutSiteEntityInput
   safetyForms?: Prisma.SafetyFormUncheckedCreateNestedManyWithoutSiteEntityInput
   workIncidents?: Prisma.WorkIncidentUncheckedCreateNestedManyWithoutSiteEntityInput
@@ -1440,6 +1647,7 @@ export type SiteUncheckedCreateWithoutManagerAssignmentsInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteUncheckedCreateNestedManyWithoutSiteEntityInput
   employees?: Prisma.SiteWorkActivityStatusUncheckedCreateNestedManyWithoutSiteEntityInput
   permitTypeRules?: Prisma.PermitTypeRuleUncheckedCreateNestedManyWithoutSiteEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedCreateNestedManyWithoutSiteEntityInput
 }
 
 export type SiteCreateOrConnectWithoutManagerAssignmentsInput = {
@@ -1465,6 +1673,7 @@ export type SiteUpdateWithoutManagerAssignmentsInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   companyEntity?: Prisma.CompanyUpdateOneRequiredWithoutSitesNestedInput
   addressEntity?: Prisma.AddressUpdateOneWithoutSitesNestedInput
   permits?: Prisma.PermitUpdateManyWithoutSiteEntityNestedInput
@@ -1474,6 +1683,7 @@ export type SiteUpdateWithoutManagerAssignmentsInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteUpdateManyWithoutSiteEntityNestedInput
   employees?: Prisma.SiteWorkActivityStatusUpdateManyWithoutSiteEntityNestedInput
   permitTypeRules?: Prisma.PermitTypeRuleUpdateManyWithoutSiteEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUpdateManyWithoutSiteEntityNestedInput
 }
 
 export type SiteUncheckedUpdateWithoutManagerAssignmentsInput = {
@@ -1485,6 +1695,7 @@ export type SiteUncheckedUpdateWithoutManagerAssignmentsInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   permits?: Prisma.PermitUncheckedUpdateManyWithoutSiteEntityNestedInput
   safetyForms?: Prisma.SafetyFormUncheckedUpdateManyWithoutSiteEntityNestedInput
   workIncidents?: Prisma.WorkIncidentUncheckedUpdateManyWithoutSiteEntityNestedInput
@@ -1492,6 +1703,7 @@ export type SiteUncheckedUpdateWithoutManagerAssignmentsInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteUncheckedUpdateManyWithoutSiteEntityNestedInput
   employees?: Prisma.SiteWorkActivityStatusUncheckedUpdateManyWithoutSiteEntityNestedInput
   permitTypeRules?: Prisma.PermitTypeRuleUncheckedUpdateManyWithoutSiteEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedUpdateManyWithoutSiteEntityNestedInput
 }
 
 export type SiteCreateManyCompanyEntityInput = {
@@ -1502,6 +1714,7 @@ export type SiteCreateManyCompanyEntityInput = {
   inactive?: boolean | null
   siteSettings?: string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
 }
 
 export type SiteUpdateWithoutCompanyEntityInput = {
@@ -1511,6 +1724,7 @@ export type SiteUpdateWithoutCompanyEntityInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   addressEntity?: Prisma.AddressUpdateOneWithoutSitesNestedInput
   managerAssignments?: Prisma.ManagerAssignmentUpdateManyWithoutSiteEntityNestedInput
   permits?: Prisma.PermitUpdateManyWithoutSiteEntityNestedInput
@@ -1520,6 +1734,7 @@ export type SiteUpdateWithoutCompanyEntityInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteUpdateManyWithoutSiteEntityNestedInput
   employees?: Prisma.SiteWorkActivityStatusUpdateManyWithoutSiteEntityNestedInput
   permitTypeRules?: Prisma.PermitTypeRuleUpdateManyWithoutSiteEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUpdateManyWithoutSiteEntityNestedInput
 }
 
 export type SiteUncheckedUpdateWithoutCompanyEntityInput = {
@@ -1530,6 +1745,7 @@ export type SiteUncheckedUpdateWithoutCompanyEntityInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   managerAssignments?: Prisma.ManagerAssignmentUncheckedUpdateManyWithoutSiteEntityNestedInput
   permits?: Prisma.PermitUncheckedUpdateManyWithoutSiteEntityNestedInput
   safetyForms?: Prisma.SafetyFormUncheckedUpdateManyWithoutSiteEntityNestedInput
@@ -1538,6 +1754,7 @@ export type SiteUncheckedUpdateWithoutCompanyEntityInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteUncheckedUpdateManyWithoutSiteEntityNestedInput
   employees?: Prisma.SiteWorkActivityStatusUncheckedUpdateManyWithoutSiteEntityNestedInput
   permitTypeRules?: Prisma.PermitTypeRuleUncheckedUpdateManyWithoutSiteEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedUpdateManyWithoutSiteEntityNestedInput
 }
 
 export type SiteUncheckedUpdateManyWithoutCompanyEntityInput = {
@@ -1548,6 +1765,7 @@ export type SiteUncheckedUpdateManyWithoutCompanyEntityInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
 }
 
 export type SiteCreateManyAddressEntityInput = {
@@ -1558,6 +1776,7 @@ export type SiteCreateManyAddressEntityInput = {
   inactive?: boolean | null
   siteSettings?: string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: boolean | null
 }
 
 export type SiteUpdateWithoutAddressEntityInput = {
@@ -1567,6 +1786,7 @@ export type SiteUpdateWithoutAddressEntityInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   companyEntity?: Prisma.CompanyUpdateOneRequiredWithoutSitesNestedInput
   managerAssignments?: Prisma.ManagerAssignmentUpdateManyWithoutSiteEntityNestedInput
   permits?: Prisma.PermitUpdateManyWithoutSiteEntityNestedInput
@@ -1576,6 +1796,7 @@ export type SiteUpdateWithoutAddressEntityInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteUpdateManyWithoutSiteEntityNestedInput
   employees?: Prisma.SiteWorkActivityStatusUpdateManyWithoutSiteEntityNestedInput
   permitTypeRules?: Prisma.PermitTypeRuleUpdateManyWithoutSiteEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUpdateManyWithoutSiteEntityNestedInput
 }
 
 export type SiteUncheckedUpdateWithoutAddressEntityInput = {
@@ -1586,6 +1807,7 @@ export type SiteUncheckedUpdateWithoutAddressEntityInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   managerAssignments?: Prisma.ManagerAssignmentUncheckedUpdateManyWithoutSiteEntityNestedInput
   permits?: Prisma.PermitUncheckedUpdateManyWithoutSiteEntityNestedInput
   safetyForms?: Prisma.SafetyFormUncheckedUpdateManyWithoutSiteEntityNestedInput
@@ -1594,6 +1816,7 @@ export type SiteUncheckedUpdateWithoutAddressEntityInput = {
   subcontractorToSites?: Prisma.SubcontractorToSiteUncheckedUpdateManyWithoutSiteEntityNestedInput
   employees?: Prisma.SiteWorkActivityStatusUncheckedUpdateManyWithoutSiteEntityNestedInput
   permitTypeRules?: Prisma.PermitTypeRuleUncheckedUpdateManyWithoutSiteEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedUpdateManyWithoutSiteEntityNestedInput
 }
 
 export type SiteUncheckedUpdateManyWithoutAddressEntityInput = {
@@ -1604,6 +1827,7 @@ export type SiteUncheckedUpdateManyWithoutAddressEntityInput = {
   inactive?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteSettings?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
   safetyTaskRules?: Prisma.NullableJsonNullValueInput | runtime.InputJsonValue
+  autoAttendance?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
 }
 
 
@@ -1620,6 +1844,7 @@ export type SiteCountOutputType = {
   subcontractorToSites: number
   employees: number
   permitTypeRules: number
+  attendancesDaily: number
 }
 
 export type SiteCountOutputTypeSelect<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
@@ -1631,6 +1856,7 @@ export type SiteCountOutputTypeSelect<ExtArgs extends runtime.Types.Extensions.I
   subcontractorToSites?: boolean | SiteCountOutputTypeCountSubcontractorToSitesArgs
   employees?: boolean | SiteCountOutputTypeCountEmployeesArgs
   permitTypeRules?: boolean | SiteCountOutputTypeCountPermitTypeRulesArgs
+  attendancesDaily?: boolean | SiteCountOutputTypeCountAttendancesDailyArgs
 }
 
 /**
@@ -1699,6 +1925,13 @@ export type SiteCountOutputTypeCountPermitTypeRulesArgs<ExtArgs extends runtime.
   where?: Prisma.PermitTypeRuleWhereInput
 }
 
+/**
+ * SiteCountOutputType without action
+ */
+export type SiteCountOutputTypeCountAttendancesDailyArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  where?: Prisma.AttendanceDailyWhereInput
+}
+
 
 export type SiteSelect<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = runtime.Types.Extensions.GetSelect<{
   id?: boolean
@@ -1709,6 +1942,7 @@ export type SiteSelect<ExtArgs extends runtime.Types.Extensions.InternalArgs = r
   inactive?: boolean
   siteSettings?: boolean
   safetyTaskRules?: boolean
+  autoAttendance?: boolean
   companyEntity?: boolean | Prisma.CompanyDefaultArgs<ExtArgs>
   addressEntity?: boolean | Prisma.Site$addressEntityArgs<ExtArgs>
   managerAssignments?: boolean | Prisma.Site$managerAssignmentsArgs<ExtArgs>
@@ -1719,6 +1953,7 @@ export type SiteSelect<ExtArgs extends runtime.Types.Extensions.InternalArgs = r
   subcontractorToSites?: boolean | Prisma.Site$subcontractorToSitesArgs<ExtArgs>
   employees?: boolean | Prisma.Site$employeesArgs<ExtArgs>
   permitTypeRules?: boolean | Prisma.Site$permitTypeRulesArgs<ExtArgs>
+  attendancesDaily?: boolean | Prisma.Site$attendancesDailyArgs<ExtArgs>
   _count?: boolean | Prisma.SiteCountOutputTypeDefaultArgs<ExtArgs>
 }, ExtArgs["result"]["site"]>
 
@@ -1733,9 +1968,10 @@ export type SiteSelectScalar = {
   inactive?: boolean
   siteSettings?: boolean
   safetyTaskRules?: boolean
+  autoAttendance?: boolean
 }
 
-export type SiteOmit<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = runtime.Types.Extensions.GetOmit<"id" | "name" | "timezone" | "ownerCompany" | "address" | "inactive" | "siteSettings" | "safetyTaskRules", ExtArgs["result"]["site"]>
+export type SiteOmit<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = runtime.Types.Extensions.GetOmit<"id" | "name" | "timezone" | "ownerCompany" | "address" | "inactive" | "siteSettings" | "safetyTaskRules" | "autoAttendance", ExtArgs["result"]["site"]>
 export type SiteInclude<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
   companyEntity?: boolean | Prisma.CompanyDefaultArgs<ExtArgs>
   addressEntity?: boolean | Prisma.Site$addressEntityArgs<ExtArgs>
@@ -1747,6 +1983,7 @@ export type SiteInclude<ExtArgs extends runtime.Types.Extensions.InternalArgs =
   subcontractorToSites?: boolean | Prisma.Site$subcontractorToSitesArgs<ExtArgs>
   employees?: boolean | Prisma.Site$employeesArgs<ExtArgs>
   permitTypeRules?: boolean | Prisma.Site$permitTypeRulesArgs<ExtArgs>
+  attendancesDaily?: boolean | Prisma.Site$attendancesDailyArgs<ExtArgs>
   _count?: boolean | Prisma.SiteCountOutputTypeDefaultArgs<ExtArgs>
 }
 
@@ -1763,6 +2000,7 @@ export type $SitePayload<ExtArgs extends runtime.Types.Extensions.InternalArgs =
     subcontractorToSites: Prisma.$SubcontractorToSitePayload<ExtArgs>[]
     employees: Prisma.$SiteWorkActivityStatusPayload<ExtArgs>[]
     permitTypeRules: Prisma.$PermitTypeRulePayload<ExtArgs>[]
+    attendancesDaily: Prisma.$AttendanceDailyPayload<ExtArgs>[]
   }
   scalars: runtime.Types.Extensions.GetPayloadResult<{
     id: string
@@ -1773,6 +2011,7 @@ export type $SitePayload<ExtArgs extends runtime.Types.Extensions.InternalArgs =
     inactive: boolean | null
     siteSettings: string | null
     safetyTaskRules: runtime.JsonValue | null
+    autoAttendance: boolean | null
   }, ExtArgs["result"]["site"]>
   composites: {}
 }
@@ -2123,6 +2362,7 @@ export interface Prisma__SiteClient<T, Null = never, ExtArgs extends runtime.Typ
   subcontractorToSites<T extends Prisma.Site$subcontractorToSitesArgs<ExtArgs> = {}>(args?: Prisma.Subset<T, Prisma.Site$subcontractorToSitesArgs<ExtArgs>>): Prisma.PrismaPromise<runtime.Types.Result.GetResult<Prisma.$SubcontractorToSitePayload<ExtArgs>, T, "findMany", GlobalOmitOptions> | Null>
   employees<T extends Prisma.Site$employeesArgs<ExtArgs> = {}>(args?: Prisma.Subset<T, Prisma.Site$employeesArgs<ExtArgs>>): Prisma.PrismaPromise<runtime.Types.Result.GetResult<Prisma.$SiteWorkActivityStatusPayload<ExtArgs>, T, "findMany", GlobalOmitOptions> | Null>
   permitTypeRules<T extends Prisma.Site$permitTypeRulesArgs<ExtArgs> = {}>(args?: Prisma.Subset<T, Prisma.Site$permitTypeRulesArgs<ExtArgs>>): Prisma.PrismaPromise<runtime.Types.Result.GetResult<Prisma.$PermitTypeRulePayload<ExtArgs>, T, "findMany", GlobalOmitOptions> | Null>
+  attendancesDaily<T extends Prisma.Site$attendancesDailyArgs<ExtArgs> = {}>(args?: Prisma.Subset<T, Prisma.Site$attendancesDailyArgs<ExtArgs>>): Prisma.PrismaPromise<runtime.Types.Result.GetResult<Prisma.$AttendanceDailyPayload<ExtArgs>, T, "findMany", GlobalOmitOptions> | Null>
   /**
    * Attaches callbacks for the resolution and/or rejection of the Promise.
    * @param onfulfilled The callback to execute when the Promise is resolved.
@@ -2160,6 +2400,7 @@ export interface SiteFieldRefs {
   readonly inactive: Prisma.FieldRef<"Site", 'Boolean'>
   readonly siteSettings: Prisma.FieldRef<"Site", 'String'>
   readonly safetyTaskRules: Prisma.FieldRef<"Site", 'Json'>
+  readonly autoAttendance: Prisma.FieldRef<"Site", 'Boolean'>
 }
     
 
@@ -2713,6 +2954,30 @@ export type Site$permitTypeRulesArgs<ExtArgs extends runtime.Types.Extensions.In
   distinct?: Prisma.PermitTypeRuleScalarFieldEnum | Prisma.PermitTypeRuleScalarFieldEnum[]
 }
 
+/**
+ * Site.attendancesDaily
+ */
+export type Site$attendancesDailyArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Select specific fields to fetch from the AttendanceDaily
+   */
+  select?: Prisma.AttendanceDailySelect<ExtArgs> | null
+  /**
+   * Omit specific fields from the AttendanceDaily
+   */
+  omit?: Prisma.AttendanceDailyOmit<ExtArgs> | null
+  /**
+   * Choose, which related nodes to fetch as well
+   */
+  include?: Prisma.AttendanceDailyInclude<ExtArgs> | null
+  where?: Prisma.AttendanceDailyWhereInput
+  orderBy?: Prisma.AttendanceDailyOrderByWithRelationInput | Prisma.AttendanceDailyOrderByWithRelationInput[]
+  cursor?: Prisma.AttendanceDailyWhereUniqueInput
+  take?: number
+  skip?: number
+  distinct?: Prisma.AttendanceDailyScalarFieldEnum | Prisma.AttendanceDailyScalarFieldEnum[]
+}
+
 /**
  * Site without action
  */
```

</details>

<details>
<summary><code>nest-server/apps/safety-tasks/src/shared/infrastructure/prisma/generated/models/SiteWorkActivityStatus.ts</code> · modified · +350 −1 · generated</summary>

```diff
@@ -29,6 +29,8 @@ export type SiteWorkActivityStatusMinAggregateOutputType = {
   site: string | null
   employee: string | null
   stickerNumber: string | null
+  subcontractorId: string | null
+  C_presentOnSite: boolean | null
 }
 
 export type SiteWorkActivityStatusMaxAggregateOutputType = {
@@ -36,6 +38,8 @@ export type SiteWorkActivityStatusMaxAggregateOutputType = {
   site: string | null
   employee: string | null
   stickerNumber: string | null
+  subcontractorId: string | null
+  C_presentOnSite: boolean | null
 }
 
 export type SiteWorkActivityStatusCountAggregateOutputType = {
@@ -43,6 +47,8 @@ export type SiteWorkActivityStatusCountAggregateOutputType = {
   site: number
   employee: number
   stickerNumber: number
+  subcontractorId: number
+  C_presentOnSite: number
   _all: number
 }
 
@@ -52,6 +58,8 @@ export type SiteWorkActivityStatusMinAggregateInputType = {
   site?: true
   employee?: true
   stickerNumber?: true
+  subcontractorId?: true
+  C_presentOnSite?: true
 }
 
 export type SiteWorkActivityStatusMaxAggregateInputType = {
@@ -59,6 +67,8 @@ export type SiteWorkActivityStatusMaxAggregateInputType = {
   site?: true
   employee?: true
   stickerNumber?: true
+  subcontractorId?: true
+  C_presentOnSite?: true
 }
 
 export type SiteWorkActivityStatusCountAggregateInputType = {
@@ -66,6 +76,8 @@ export type SiteWorkActivityStatusCountAggregateInputType = {
   site?: true
   employee?: true
   stickerNumber?: true
+  subcontractorId?: true
+  C_presentOnSite?: true
   _all?: true
 }
 
@@ -146,6 +158,8 @@ export type SiteWorkActivityStatusGroupByOutputType = {
   site: string
   employee: string
   stickerNumber: string | null
+  subcontractorId: string
+  C_presentOnSite: boolean | null
   _count: SiteWorkActivityStatusCountAggregateOutputType | null
   _min: SiteWorkActivityStatusMinAggregateOutputType | null
   _max: SiteWorkActivityStatusMaxAggregateOutputType | null
@@ -174,8 +188,12 @@ export type SiteWorkActivityStatusWhereInput = {
   site?: Prisma.StringFilter<"SiteWorkActivityStatus"> | string
   employee?: Prisma.StringFilter<"SiteWorkActivityStatus"> | string
   stickerNumber?: Prisma.StringNullableFilter<"SiteWorkActivityStatus"> | string | null
+  subcontractorId?: Prisma.StringFilter<"SiteWorkActivityStatus"> | string
+  C_presentOnSite?: Prisma.BoolNullableFilter<"SiteWorkActivityStatus"> | boolean | null
   siteEntity?: Prisma.XOR<Prisma.SiteScalarRelationFilter, Prisma.SiteWhereInput>
   employeeEntity?: Prisma.XOR<Prisma.EmployeeScalarRelationFilter, Prisma.EmployeeWhereInput>
+  attendanceStatuses?: Prisma.AttendanceStatusListRelationFilter
+  attendancesDaily?: Prisma.AttendanceDailyListRelationFilter
 }
 
 export type SiteWorkActivityStatusOrderByWithRelationInput = {
@@ -183,8 +201,12 @@ export type SiteWorkActivityStatusOrderByWithRelationInput = {
   site?: Prisma.SortOrder
   employee?: Prisma.SortOrder
   stickerNumber?: Prisma.SortOrderInput | Prisma.SortOrder
+  subcontractorId?: Prisma.SortOrder
+  C_presentOnSite?: Prisma.SortOrderInput | Prisma.SortOrder
   siteEntity?: Prisma.SiteOrderByWithRelationInput
   employeeEntity?: Prisma.EmployeeOrderByWithRelationInput
+  attendanceStatuses?: Prisma.AttendanceStatusOrderByRelationAggregateInput
+  attendancesDaily?: Prisma.AttendanceDailyOrderByRelationAggregateInput
   _relevance?: Prisma.SiteWorkActivityStatusOrderByRelevanceInput
 }
 
@@ -196,8 +218,12 @@ export type SiteWorkActivityStatusWhereUniqueInput = Prisma.AtLeast<{
   site?: Prisma.StringFilter<"SiteWorkActivityStatus"> | string
   employee?: Prisma.StringFilter<"SiteWorkActivityStatus"> | string
   stickerNumber?: Prisma.StringNullableFilter<"SiteWorkActivityStatus"> | string | null
+  subcontractorId?: Prisma.StringFilter<"SiteWorkActivityStatus"> | string
+  C_presentOnSite?: Prisma.BoolNullableFilter<"SiteWorkActivityStatus"> | boolean | null
   siteEntity?: Prisma.XOR<Prisma.SiteScalarRelationFilter, Prisma.SiteWhereInput>
   employeeEntity?: Prisma.XOR<Prisma.EmployeeScalarRelationFilter, Prisma.EmployeeWhereInput>
+  attendanceStatuses?: Prisma.AttendanceStatusListRelationFilter
+  attendancesDaily?: Prisma.AttendanceDailyListRelationFilter
 }, "id">
 
 export type SiteWorkActivityStatusOrderByWithAggregationInput = {
@@ -205,6 +231,8 @@ export type SiteWorkActivityStatusOrderByWithAggregationInput = {
   site?: Prisma.SortOrder
   employee?: Prisma.SortOrder
   stickerNumber?: Prisma.SortOrderInput | Prisma.SortOrder
+  subcontractorId?: Prisma.SortOrder
+  C_presentOnSite?: Prisma.SortOrderInput | Prisma.SortOrder
   _count?: Prisma.SiteWorkActivityStatusCountOrderByAggregateInput
   _max?: Prisma.SiteWorkActivityStatusMaxOrderByAggregateInput
   _min?: Prisma.SiteWorkActivityStatusMinOrderByAggregateInput
@@ -218,13 +246,19 @@ export type SiteWorkActivityStatusScalarWhereWithAggregatesInput = {
   site?: Prisma.StringWithAggregatesFilter<"SiteWorkActivityStatus"> | string
   employee?: Prisma.StringWithAggregatesFilter<"SiteWorkActivityStatus"> | string
   stickerNumber?: Prisma.StringNullableWithAggregatesFilter<"SiteWorkActivityStatus"> | string | null
+  subcontractorId?: Prisma.StringWithAggregatesFilter<"SiteWorkActivityStatus"> | string
+  C_presentOnSite?: Prisma.BoolNullableWithAggregatesFilter<"SiteWorkActivityStatus"> | boolean | null
 }
 
 export type SiteWorkActivityStatusCreateInput = {
   id: string
   stickerNumber?: string | null
+  subcontractorId: string
+  C_presentOnSite?: boolean | null
   siteEntity: Prisma.SiteCreateNestedOneWithoutEmployeesInput
   employeeEntity: Prisma.EmployeeCreateNestedOneWithoutSitesInput
+  attendanceStatuses?: Prisma.AttendanceStatusCreateNestedManyWithoutSiteWorkActivityStatusEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyCreateNestedManyWithoutSiteWorkActivityStatusEntityInput
 }
 
 export type SiteWorkActivityStatusUncheckedCreateInput = {
@@ -232,13 +266,21 @@ export type SiteWorkActivityStatusUncheckedCreateInput = {
   site: string
   employee: string
   stickerNumber?: string | null
+  subcontractorId: string
+  C_presentOnSite?: boolean | null
+  attendanceStatuses?: Prisma.AttendanceStatusUncheckedCreateNestedManyWithoutSiteWorkActivityStatusEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedCreateNestedManyWithoutSiteWorkActivityStatusEntityInput
 }
 
 export type SiteWorkActivityStatusUpdateInput = {
   id?: Prisma.StringFieldUpdateOperationsInput | string
   stickerNumber?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+  subcontractorId?: Prisma.StringFieldUpdateOperationsInput | string
+  C_presentOnSite?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteEntity?: Prisma.SiteUpdateOneRequiredWithoutEmployeesNestedInput
   employeeEntity?: Prisma.EmployeeUpdateOneRequiredWithoutSitesNestedInput
+  attendanceStatuses?: Prisma.AttendanceStatusUpdateManyWithoutSiteWorkActivityStatusEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUpdateManyWithoutSiteWorkActivityStatusEntityNestedInput
 }
 
 export type SiteWorkActivityStatusUncheckedUpdateInput = {
@@ -246,6 +288,10 @@ export type SiteWorkActivityStatusUncheckedUpdateInput = {
   site?: Prisma.StringFieldUpdateOperationsInput | string
   employee?: Prisma.StringFieldUpdateOperationsInput | string
   stickerNumber?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+  subcontractorId?: Prisma.StringFieldUpdateOperationsInput | string
+  C_presentOnSite?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
+  attendanceStatuses?: Prisma.AttendanceStatusUncheckedUpdateManyWithoutSiteWorkActivityStatusEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedUpdateManyWithoutSiteWorkActivityStatusEntityNestedInput
 }
 
 export type SiteWorkActivityStatusCreateManyInput = {
@@ -253,11 +299,15 @@ export type SiteWorkActivityStatusCreateManyInput = {
   site: string
   employee: string
   stickerNumber?: string | null
+  subcontractorId: string
+  C_presentOnSite?: boolean | null
 }
 
 export type SiteWorkActivityStatusUpdateManyMutationInput = {
   id?: Prisma.StringFieldUpdateOperationsInput | string
   stickerNumber?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+  subcontractorId?: Prisma.StringFieldUpdateOperationsInput | string
+  C_presentOnSite?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
 }
 
 export type SiteWorkActivityStatusUncheckedUpdateManyInput = {
@@ -265,6 +315,8 @@ export type SiteWorkActivityStatusUncheckedUpdateManyInput = {
   site?: Prisma.StringFieldUpdateOperationsInput | string
   employee?: Prisma.StringFieldUpdateOperationsInput | string
   stickerNumber?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+  subcontractorId?: Prisma.StringFieldUpdateOperationsInput | string
+  C_presentOnSite?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
 }
 
 export type SiteWorkActivityStatusListRelationFilter = {
@@ -288,6 +340,8 @@ export type SiteWorkActivityStatusCountOrderByAggregateInput = {
   site?: Prisma.SortOrder
   employee?: Prisma.SortOrder
   stickerNumber?: Prisma.SortOrder
+  subcontractorId?: Prisma.SortOrder
+  C_presentOnSite?: Prisma.SortOrder
 }
 
 export type SiteWorkActivityStatusMaxOrderByAggregateInput = {
@@ -295,6 +349,8 @@ export type SiteWorkActivityStatusMaxOrderByAggregateInput = {
   site?: Prisma.SortOrder
   employee?: Prisma.SortOrder
   stickerNumber?: Prisma.SortOrder
+  subcontractorId?: Prisma.SortOrder
+  C_presentOnSite?: Prisma.SortOrder
 }
 
 export type SiteWorkActivityStatusMinOrderByAggregateInput = {
@@ -302,6 +358,13 @@ export type SiteWorkActivityStatusMinOrderByAggregateInput = {
   site?: Prisma.SortOrder
   employee?: Prisma.SortOrder
   stickerNumber?: Prisma.SortOrder
+  subcontractorId?: Prisma.SortOrder
+  C_presentOnSite?: Prisma.SortOrder
+}
+
+export type SiteWorkActivityStatusScalarRelationFilter = {
+  is?: Prisma.SiteWorkActivityStatusWhereInput
+  isNot?: Prisma.SiteWorkActivityStatusWhereInput
 }
 
 export type SiteWorkActivityStatusCreateNestedManyWithoutEmployeeEntityInput = {
@@ -346,6 +409,34 @@ export type SiteWorkActivityStatusUncheckedUpdateManyWithoutEmployeeEntityNested
   deleteMany?: Prisma.SiteWorkActivityStatusScalarWhereInput | Prisma.SiteWorkActivityStatusScalarWhereInput[]
 }
 
+export type SiteWorkActivityStatusCreateNestedOneWithoutAttendancesDailyInput = {
+  create?: Prisma.XOR<Prisma.SiteWorkActivityStatusCreateWithoutAttendancesDailyInput, Prisma.SiteWorkActivityStatusUncheckedCreateWithoutAttendancesDailyInput>
+  connectOrCreate?: Prisma.SiteWorkActivityStatusCreateOrConnectWithoutAttendancesDailyInput
+  connect?: Prisma.SiteWorkActivityStatusWhereUniqueInput
+}
+
+export type SiteWorkActivityStatusUpdateOneRequiredWithoutAttendancesDailyNestedInput = {
+  create?: Prisma.XOR<Prisma.SiteWorkActivityStatusCreateWithoutAttendancesDailyInput, Prisma.SiteWorkActivityStatusUncheckedCreateWithoutAttendancesDailyInput>
+  connectOrCreate?: Prisma.SiteWorkActivityStatusCreateOrConnectWithoutAttendancesDailyInput
+  upsert?: Prisma.SiteWorkActivityStatusUpsertWithoutAttendancesDailyInput
+  connect?: Prisma.SiteWorkActivityStatusWhereUniqueInput
+  update?: Prisma.XOR<Prisma.XOR<Prisma.SiteWorkActivityStatusUpdateToOneWithWhereWithoutAttendancesDailyInput, Prisma.SiteWorkActivityStatusUpdateWithoutAttendancesDailyInput>, Prisma.SiteWorkActivityStatusUncheckedUpdateWithoutAttendancesDailyInput>
+}
+
+export type SiteWorkActivityStatusCreateNestedOneWithoutAttendanceStatusesInput = {
+  create?: Prisma.XOR<Prisma.SiteWorkActivityStatusCreateWithoutAttendanceStatusesInput, Prisma.SiteWorkActivityStatusUncheckedCreateWithoutAttendanceStatusesInput>
+  connectOrCreate?: Prisma.SiteWorkActivityStatusCreateOrConnectWithoutAttendanceStatusesInput
+  connect?: Prisma.SiteWorkActivityStatusWhereUniqueInput
+}
+
+export type SiteWorkActivityStatusUpdateOneRequiredWithoutAttendanceStatusesNestedInput = {
+  create?: Prisma.XOR<Prisma.SiteWorkActivityStatusCreateWithoutAttendanceStatusesInput, Prisma.SiteWorkActivityStatusUncheckedCreateWithoutAttendanceStatusesInput>
+  connectOrCreate?: Prisma.SiteWorkActivityStatusCreateOrConnectWithoutAttendanceStatusesInput
+  upsert?: Prisma.SiteWorkActivityStatusUpsertWithoutAttendanceStatusesInput
+  connect?: Prisma.SiteWorkActivityStatusWhereUniqueInput
+  update?: Prisma.XOR<Prisma.XOR<Prisma.SiteWorkActivityStatusUpdateToOneWithWhereWithoutAttendanceStatusesInput, Prisma.SiteWorkActivityStatusUpdateWithoutAttendanceStatusesInput>, Prisma.SiteWorkActivityStatusUncheckedUpdateWithoutAttendanceStatusesInput>
+}
+
 export type SiteWorkActivityStatusCreateNestedManyWithoutSiteEntityInput = {
   create?: Prisma.XOR<Prisma.SiteWorkActivityStatusCreateWithoutSiteEntityInput, Prisma.SiteWorkActivityStatusUncheckedCreateWithoutSiteEntityInput> | Prisma.SiteWorkActivityStatusCreateWithoutSiteEntityInput[] | Prisma.SiteWorkActivityStatusUncheckedCreateWithoutSiteEntityInput[]
   connectOrCreate?: Prisma.SiteWorkActivityStatusCreateOrConnectWithoutSiteEntityInput | Prisma.SiteWorkActivityStatusCreateOrConnectWithoutSiteEntityInput[]
@@ -391,13 +482,21 @@ export type SiteWorkActivityStatusUncheckedUpdateManyWithoutSiteEntityNestedInpu
 export type SiteWorkActivityStatusCreateWithoutEmployeeEntityInput = {
   id: string
   stickerNumber?: string | null
+  subcontractorId: string
+  C_presentOnSite?: boolean | null
   siteEntity: Prisma.SiteCreateNestedOneWithoutEmployeesInput
+  attendanceStatuses?: Prisma.AttendanceStatusCreateNestedManyWithoutSiteWorkActivityStatusEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyCreateNestedManyWithoutSiteWorkActivityStatusEntityInput
 }
 
 export type SiteWorkActivityStatusUncheckedCreateWithoutEmployeeEntityInput = {
   id: string
   site: string
   stickerNumber?: string | null
+  subcontractorId: string
+  C_presentOnSite?: boolean | null
+  attendanceStatuses?: Prisma.AttendanceStatusUncheckedCreateNestedManyWithoutSiteWorkActivityStatusEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedCreateNestedManyWithoutSiteWorkActivityStatusEntityInput
 }
 
 export type SiteWorkActivityStatusCreateOrConnectWithoutEmployeeEntityInput = {
@@ -434,18 +533,140 @@ export type SiteWorkActivityStatusScalarWhereInput = {
   site?: Prisma.StringFilter<"SiteWorkActivityStatus"> | string
   employee?: Prisma.StringFilter<"SiteWorkActivityStatus"> | string
   stickerNumber?: Prisma.StringNullableFilter<"SiteWorkActivityStatus"> | string | null
+  subcontractorId?: Prisma.StringFilter<"SiteWorkActivityStatus"> | string
+  C_presentOnSite?: Prisma.BoolNullableFilter<"SiteWorkActivityStatus"> | boolean | null
+}
+
+export type SiteWorkActivityStatusCreateWithoutAttendancesDailyInput = {
+  id: string
+  stickerNumber?: string | null
+  subcontractorId: string
+  C_presentOnSite?: boolean | null
+  siteEntity: Prisma.SiteCreateNestedOneWithoutEmployeesInput
+  employeeEntity: Prisma.EmployeeCreateNestedOneWithoutSitesInput
+  attendanceStatuses?: Prisma.AttendanceStatusCreateNestedManyWithoutSiteWorkActivityStatusEntityInput
+}
+
+export type SiteWorkActivityStatusUncheckedCreateWithoutAttendancesDailyInput = {
+  id: string
+  site: string
+  employee: string
+  stickerNumber?: string | null
+  subcontractorId: string
+  C_presentOnSite?: boolean | null
+  attendanceStatuses?: Prisma.AttendanceStatusUncheckedCreateNestedManyWithoutSiteWorkActivityStatusEntityInput
+}
+
+export type SiteWorkActivityStatusCreateOrConnectWithoutAttendancesDailyInput = {
+  where: Prisma.SiteWorkActivityStatusWhereUniqueInput
+  create: Prisma.XOR<Prisma.SiteWorkActivityStatusCreateWithoutAttendancesDailyInput, Prisma.SiteWorkActivityStatusUncheckedCreateWithoutAttendancesDailyInput>
+}
+
+export type SiteWorkActivityStatusUpsertWithoutAttendancesDailyInput = {
+  update: Prisma.XOR<Prisma.SiteWorkActivityStatusUpdateWithoutAttendancesDailyInput, Prisma.SiteWorkActivityStatusUncheckedUpdateWithoutAttendancesDailyInput>
+  create: Prisma.XOR<Prisma.SiteWorkActivityStatusCreateWithoutAttendancesDailyInput, Prisma.SiteWorkActivityStatusUncheckedCreateWithoutAttendancesDailyInput>
+  where?: Prisma.SiteWorkActivityStatusWhereInput
+}
+
+export type SiteWorkActivityStatusUpdateToOneWithWhereWithoutAttendancesDailyInput = {
+  where?: Prisma.SiteWorkActivityStatusWhereInput
+  data: Prisma.XOR<Prisma.SiteWorkActivityStatusUpdateWithoutAttendancesDailyInput, Prisma.SiteWorkActivityStatusUncheckedUpdateWithoutAttendancesDailyInput>
+}
+
+export type SiteWorkActivityStatusUpdateWithoutAttendancesDailyInput = {
+  id?: Prisma.StringFieldUpdateOperationsInput | string
+  stickerNumber?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+  subcontractorId?: Prisma.StringFieldUpdateOperationsInput | string
+  C_presentOnSite?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
+  siteEntity?: Prisma.SiteUpdateOneRequiredWithoutEmployeesNestedInput
+  employeeEntity?: Prisma.EmployeeUpdateOneRequiredWithoutSitesNestedInput
+  attendanceStatuses?: Prisma.AttendanceStatusUpdateManyWithoutSiteWorkActivityStatusEntityNestedInput
+}
+
+export type SiteWorkActivityStatusUncheckedUpdateWithoutAttendancesDailyInput = {
+  id?: Prisma.StringFieldUpdateOperationsInput | string
+  site?: Prisma.StringFieldUpdateOperationsInput | string
+  employee?: Prisma.StringFieldUpdateOperationsInput | string
+  stickerNumber?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+  subcontractorId?: Prisma.StringFieldUpdateOperationsInput | string
+  C_presentOnSite?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
+  attendanceStatuses?: Prisma.AttendanceStatusUncheckedUpdateManyWithoutSiteWorkActivityStatusEntityNestedInput
+}
+
+export type SiteWorkActivityStatusCreateWithoutAttendanceStatusesInput = {
+  id: string
+  stickerNumber?: string | null
+  subcontractorId: string
+  C_presentOnSite?: boolean | null
+  siteEntity: Prisma.SiteCreateNestedOneWithoutEmployeesInput
+  employeeEntity: Prisma.EmployeeCreateNestedOneWithoutSitesInput
+  attendancesDaily?: Prisma.AttendanceDailyCreateNestedManyWithoutSiteWorkActivityStatusEntityInput
+}
+
+export type SiteWorkActivityStatusUncheckedCreateWithoutAttendanceStatusesInput = {
+  id: string
+  site: string
+  employee: string
+  stickerNumber?: string | null
+  subcontractorId: string
+  C_presentOnSite?: boolean | null
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedCreateNestedManyWithoutSiteWorkActivityStatusEntityInput
+}
+
+export type SiteWorkActivityStatusCreateOrConnectWithoutAttendanceStatusesInput = {
+  where: Prisma.SiteWorkActivityStatusWhereUniqueInput
+  create: Prisma.XOR<Prisma.SiteWorkActivityStatusCreateWithoutAttendanceStatusesInput, Prisma.SiteWorkActivityStatusUncheckedCreateWithoutAttendanceStatusesInput>
+}
+
+export type SiteWorkActivityStatusUpsertWithoutAttendanceStatusesInput = {
+  update: Prisma.XOR<Prisma.SiteWorkActivityStatusUpdateWithoutAttendanceStatusesInput, Prisma.SiteWorkActivityStatusUncheckedUpdateWithoutAttendanceStatusesInput>
+  create: Prisma.XOR<Prisma.SiteWorkActivityStatusCreateWithoutAttendanceStatusesInput, Prisma.SiteWorkActivityStatusUncheckedCreateWithoutAttendanceStatusesInput>
+  where?: Prisma.SiteWorkActivityStatusWhereInput
+}
+
+export type SiteWorkActivityStatusUpdateToOneWithWhereWithoutAttendanceStatusesInput = {
+  where?: Prisma.SiteWorkActivityStatusWhereInput
+  data: Prisma.XOR<Prisma.SiteWorkActivityStatusUpdateWithoutAttendanceStatusesInput, Prisma.SiteWorkActivityStatusUncheckedUpdateWithoutAttendanceStatusesInput>
+}
+
+export type SiteWorkActivityStatusUpdateWithoutAttendanceStatusesInput = {
+  id?: Prisma.StringFieldUpdateOperationsInput | string
+  stickerNumber?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+  subcontractorId?: Prisma.StringFieldUpdateOperationsInput | string
+  C_presentOnSite?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
+  siteEntity?: Prisma.SiteUpdateOneRequiredWithoutEmployeesNestedInput
+  employeeEntity?: Prisma.EmployeeUpdateOneRequiredWithoutSitesNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUpdateManyWithoutSiteWorkActivityStatusEntityNestedInput
+}
+
+export type SiteWorkActivityStatusUncheckedUpdateWithoutAttendanceStatusesInput = {
+  id?: Prisma.StringFieldUpdateOperationsInput | string
+  site?: Prisma.StringFieldUpdateOperationsInput | string
+  employee?: Prisma.StringFieldUpdateOperationsInput | string
+  stickerNumber?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+  subcontractorId?: Prisma.StringFieldUpdateOperationsInput | string
+  C_presentOnSite?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedUpdateManyWithoutSiteWorkActivityStatusEntityNestedInput
 }
 
 export type SiteWorkActivityStatusCreateWithoutSiteEntityInput = {
   id: string
   stickerNumber?: string | null
+  subcontractorId: string
+  C_presentOnSite?: boolean | null
   employeeEntity: Prisma.EmployeeCreateNestedOneWithoutSitesInput
+  attendanceStatuses?: Prisma.AttendanceStatusCreateNestedManyWithoutSiteWorkActivityStatusEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyCreateNestedManyWithoutSiteWorkActivityStatusEntityInput
 }
 
 export type SiteWorkActivityStatusUncheckedCreateWithoutSiteEntityInput = {
   id: string
   employee: string
   stickerNumber?: string | null
+  subcontractorId: string
+  C_presentOnSite?: boolean | null
+  attendanceStatuses?: Prisma.AttendanceStatusUncheckedCreateNestedManyWithoutSiteWorkActivityStatusEntityInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedCreateNestedManyWithoutSiteWorkActivityStatusEntityInput
 }
 
 export type SiteWorkActivityStatusCreateOrConnectWithoutSiteEntityInput = {
@@ -478,59 +699,126 @@ export type SiteWorkActivityStatusCreateManyEmployeeEntityInput = {
   id: string
   site: string
   stickerNumber?: string | null
+  subcontractorId: string
+  C_presentOnSite?: boolean | null
 }
 
 export type SiteWorkActivityStatusUpdateWithoutEmployeeEntityInput = {
   id?: Prisma.StringFieldUpdateOperationsInput | string
   stickerNumber?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+  subcontractorId?: Prisma.StringFieldUpdateOperationsInput | string
+  C_presentOnSite?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   siteEntity?: Prisma.SiteUpdateOneRequiredWithoutEmployeesNestedInput
+  attendanceStatuses?: Prisma.AttendanceStatusUpdateManyWithoutSiteWorkActivityStatusEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUpdateManyWithoutSiteWorkActivityStatusEntityNestedInput
 }
 
 export type SiteWorkActivityStatusUncheckedUpdateWithoutEmployeeEntityInput = {
   id?: Prisma.StringFieldUpdateOperationsInput | string
   site?: Prisma.StringFieldUpdateOperationsInput | string
   stickerNumber?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+  subcontractorId?: Prisma.StringFieldUpdateOperationsInput | string
+  C_presentOnSite?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
+  attendanceStatuses?: Prisma.AttendanceStatusUncheckedUpdateManyWithoutSiteWorkActivityStatusEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedUpdateManyWithoutSiteWorkActivityStatusEntityNestedInput
 }
 
 export type SiteWorkActivityStatusUncheckedUpdateManyWithoutEmployeeEntityInput = {
   id?: Prisma.StringFieldUpdateOperationsInput | string
   site?: Prisma.StringFieldUpdateOperationsInput | string
   stickerNumber?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+  subcontractorId?: Prisma.StringFieldUpdateOperationsInput | string
+  C_presentOnSite?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
 }
 
 export type SiteWorkActivityStatusCreateManySiteEntityInput = {
   id: string
   employee: string
   stickerNumber?: string | null
+  subcontractorId: string
+  C_presentOnSite?: boolean | null
 }
 
 export type SiteWorkActivityStatusUpdateWithoutSiteEntityInput = {
   id?: Prisma.StringFieldUpdateOperationsInput | string
   stickerNumber?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+  subcontractorId?: Prisma.StringFieldUpdateOperationsInput | string
+  C_presentOnSite?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
   employeeEntity?: Prisma.EmployeeUpdateOneRequiredWithoutSitesNestedInput
+  attendanceStatuses?: Prisma.AttendanceStatusUpdateManyWithoutSiteWorkActivityStatusEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUpdateManyWithoutSiteWorkActivityStatusEntityNestedInput
 }
 
 export type SiteWorkActivityStatusUncheckedUpdateWithoutSiteEntityInput = {
   id?: Prisma.StringFieldUpdateOperationsInput | string
   employee?: Prisma.StringFieldUpdateOperationsInput | string
   stickerNumber?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+  subcontractorId?: Prisma.StringFieldUpdateOperationsInput | string
+  C_presentOnSite?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
+  attendanceStatuses?: Prisma.AttendanceStatusUncheckedUpdateManyWithoutSiteWorkActivityStatusEntityNestedInput
+  attendancesDaily?: Prisma.AttendanceDailyUncheckedUpdateManyWithoutSiteWorkActivityStatusEntityNestedInput
 }
 
 export type SiteWorkActivityStatusUncheckedUpdateManyWithoutSiteEntityInput = {
   id?: Prisma.StringFieldUpdateOperationsInput | string
   employee?: Prisma.StringFieldUpdateOperationsInput | string
   stickerNumber?: Prisma.NullableStringFieldUpdateOperationsInput | string | null
+  subcontractorId?: Prisma.StringFieldUpdateOperationsInput | string
+  C_presentOnSite?: Prisma.NullableBoolFieldUpdateOperationsInput | boolean | null
 }
 
 
+/**
+ * Count Type SiteWorkActivityStatusCountOutputType
+ */
+
+export type SiteWorkActivityStatusCountOutputType = {
+  attendanceStatuses: number
+  attendancesDaily: number
+}
+
+export type SiteWorkActivityStatusCountOutputTypeSelect<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  attendanceStatuses?: boolean | SiteWorkActivityStatusCountOutputTypeCountAttendanceStatusesArgs
+  attendancesDaily?: boolean | SiteWorkActivityStatusCountOutputTypeCountAttendancesDailyArgs
+}
+
+/**
+ * SiteWorkActivityStatusCountOutputType without action
+ */
+export type SiteWorkActivityStatusCountOutputTypeDefaultArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Select specific fields to fetch from the SiteWorkActivityStatusCountOutputType
+   */
+  select?: Prisma.SiteWorkActivityStatusCountOutputTypeSelect<ExtArgs> | null
+}
+
+/**
+ * SiteWorkActivityStatusCountOutputType without action
+ */
+export type SiteWorkActivityStatusCountOutputTypeCountAttendanceStatusesArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  where?: Prisma.AttendanceStatusWhereInput
+}
+
+/**
+ * SiteWorkActivityStatusCountOutputType without action
+ */
+export type SiteWorkActivityStatusCountOutputTypeCountAttendancesDailyArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  where?: Prisma.AttendanceDailyWhereInput
+}
+
 
 export type SiteWorkActivityStatusSelect<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = runtime.Types.Extensions.GetSelect<{
   id?: boolean
   site?: boolean
   employee?: boolean
   stickerNumber?: boolean
+  subcontractorId?: boolean
+  C_presentOnSite?: boolean
   siteEntity?: boolean | Prisma.SiteDefaultArgs<ExtArgs>
   employeeEntity?: boolean | Prisma.EmployeeDefaultArgs<ExtArgs>
+  attendanceStatuses?: boolean | Prisma.SiteWorkActivityStatus$attendanceStatusesArgs<ExtArgs>
+  attendancesDaily?: boolean | Prisma.SiteWorkActivityStatus$attendancesDailyArgs<ExtArgs>
+  _count?: boolean | Prisma.SiteWorkActivityStatusCountOutputTypeDefaultArgs<ExtArgs>
 }, ExtArgs["result"]["siteWorkActivityStatus"]>
 
 
@@ -540,12 +828,17 @@ export type SiteWorkActivityStatusSelectScalar = {
   site?: boolean
   employee?: boolean
   stickerNumber?: boolean
+  subcontractorId?: boolean
+  C_presentOnSite?: boolean
 }
 
-export type SiteWorkActivityStatusOmit<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = runtime.Types.Extensions.GetOmit<"id" | "site" | "employee" | "stickerNumber", ExtArgs["result"]["siteWorkActivityStatus"]>
+export type SiteWorkActivityStatusOmit<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = runtime.Types.Extensions.GetOmit<"id" | "site" | "employee" | "stickerNumber" | "subcontractorId" | "C_presentOnSite", ExtArgs["result"]["siteWorkActivityStatus"]>
 export type SiteWorkActivityStatusInclude<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
   siteEntity?: boolean | Prisma.SiteDefaultArgs<ExtArgs>
   employeeEntity?: boolean | Prisma.EmployeeDefaultArgs<ExtArgs>
+  attendanceStatuses?: boolean | Prisma.SiteWorkActivityStatus$attendanceStatusesArgs<ExtArgs>
+  attendancesDaily?: boolean | Prisma.SiteWorkActivityStatus$attendancesDailyArgs<ExtArgs>
+  _count?: boolean | Prisma.SiteWorkActivityStatusCountOutputTypeDefaultArgs<ExtArgs>
 }
 
 export type $SiteWorkActivityStatusPayload<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
@@ -553,12 +846,16 @@ export type $SiteWorkActivityStatusPayload<ExtArgs extends runtime.Types.Extensi
   objects: {
     siteEntity: Prisma.$SitePayload<ExtArgs>
     employeeEntity: Prisma.$EmployeePayload<ExtArgs>
+    attendanceStatuses: Prisma.$AttendanceStatusPayload<ExtArgs>[]
+    attendancesDaily: Prisma.$AttendanceDailyPayload<ExtArgs>[]
   }
   scalars: runtime.Types.Extensions.GetPayloadResult<{
     id: string
     site: string
     employee: string
     stickerNumber: string | null
+    subcontractorId: string
+    C_presentOnSite: boolean | null
   }, ExtArgs["result"]["siteWorkActivityStatus"]>
   composites: {}
 }
@@ -901,6 +1198,8 @@ export interface Prisma__SiteWorkActivityStatusClient<T, Null = never, ExtArgs e
   readonly [Symbol.toStringTag]: "PrismaPromise"
   siteEntity<T extends Prisma.SiteDefaultArgs<ExtArgs> = {}>(args?: Prisma.Subset<T, Prisma.SiteDefaultArgs<ExtArgs>>): Prisma.Prisma__SiteClient<runtime.Types.Result.GetResult<Prisma.$SitePayload<ExtArgs>, T, "findUniqueOrThrow", GlobalOmitOptions> | Null, Null, ExtArgs, GlobalOmitOptions>
   employeeEntity<T extends Prisma.EmployeeDefaultArgs<ExtArgs> = {}>(args?: Prisma.Subset<T, Prisma.EmployeeDefaultArgs<ExtArgs>>): Prisma.Prisma__EmployeeClient<runtime.Types.Result.GetResult<Prisma.$EmployeePayload<ExtArgs>, T, "findUniqueOrThrow", GlobalOmitOptions> | Null, Null, ExtArgs, GlobalOmitOptions>
+  attendanceStatuses<T extends Prisma.SiteWorkActivityStatus$attendanceStatusesArgs<ExtArgs> = {}>(args?: Prisma.Subset<T, Prisma.SiteWorkActivityStatus$attendanceStatusesArgs<ExtArgs>>): Prisma.PrismaPromise<runtime.Types.Result.GetResult<Prisma.$AttendanceStatusPayload<ExtArgs>, T, "findMany", GlobalOmitOptions> | Null>
+  attendancesDaily<T extends Prisma.SiteWorkActivityStatus$attendancesDailyArgs<ExtArgs> = {}>(args?: Prisma.Subset<T, Prisma.SiteWorkActivityStatus$attendancesDailyArgs<ExtArgs>>): Prisma.PrismaPromise<runtime.Types.Result.GetResult<Prisma.$AttendanceDailyPayload<ExtArgs>, T, "findMany", GlobalOmitOptions> | Null>
   /**
    * Attaches callbacks for the resolution and/or rejection of the Promise.
    * @param onfulfilled The callback to execute when the Promise is resolved.
@@ -934,6 +1233,8 @@ export interface SiteWorkActivityStatusFieldRefs {
   readonly site: Prisma.FieldRef<"SiteWorkActivityStatus", 'String'>
   readonly employee: Prisma.FieldRef<"SiteWorkActivityStatus", 'String'>
   readonly stickerNumber: Prisma.FieldRef<"SiteWorkActivityStatus", 'String'>
+  readonly subcontractorId: Prisma.FieldRef<"SiteWorkActivityStatus", 'String'>
+  readonly C_presentOnSite: Prisma.FieldRef<"SiteWorkActivityStatus", 'Boolean'>
 }
     
 
@@ -1276,6 +1577,54 @@ export type SiteWorkActivityStatusDeleteManyArgs<ExtArgs extends runtime.Types.E
   limit?: number
 }
 
+/**
+ * SiteWorkActivityStatus.attendanceStatuses
+ */
+export type SiteWorkActivityStatus$attendanceStatusesArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Select specific fields to fetch from the AttendanceStatus
+   */
+  select?: Prisma.AttendanceStatusSelect<ExtArgs> | null
+  /**
+   * Omit specific fields from the AttendanceStatus
+   */
+  omit?: Prisma.AttendanceStatusOmit<ExtArgs> | null
+  /**
+   * Choose, which related nodes to fetch as well
+   */
+  include?: Prisma.AttendanceStatusInclude<ExtArgs> | null
+  where?: Prisma.AttendanceStatusWhereInput
+  orderBy?: Prisma.AttendanceStatusOrderByWithRelationInput | Prisma.AttendanceStatusOrderByWithRelationInput[]
+  cursor?: Prisma.AttendanceStatusWhereUniqueInput
+  take?: number
+  skip?: number
+  distinct?: Prisma.AttendanceStatusScalarFieldEnum | Prisma.AttendanceStatusScalarFieldEnum[]
+}
+
+/**
+ * SiteWorkActivityStatus.attendancesDaily
+ */
+export type SiteWorkActivityStatus$attendancesDailyArgs<ExtArgs extends runtime.Types.Extensions.InternalArgs = runtime.Types.Extensions.DefaultArgs> = {
+  /**
+   * Select specific fields to fetch from the AttendanceDaily
+   */
+  select?: Prisma.AttendanceDailySelect<ExtArgs> | null
+  /**
+   * Omit specific fields from the AttendanceDaily
+   */
+  omit?: Prisma.AttendanceDailyOmit<ExtArgs> | null
+  /**
+   * Choose, which related nodes to fetch as well
+   */
+  include?: Prisma.AttendanceDailyInclude<ExtArgs> | null
+  where?: Prisma.AttendanceDailyWhereInput
+  orderBy?: Prisma.AttendanceDailyOrderByWithRelationInput | Prisma.AttendanceDailyOrderByWithRelationInput[]
+  cursor?: Prisma.AttendanceDailyWhereUniqueInput
+  take?: number
+  skip?: number
+  distinct?: Prisma.AttendanceDailyScalarFieldEnum | Prisma.AttendanceDailyScalarFieldEnum[]
+}
+
 /**
  * SiteWorkActivityStatus without action
  */
```

</details>

<details open>
<summary><code>nest-server/apps/safety-tasks/src/shared/infrastructure/prisma/schema.prisma</code> · modified · +28 −0</summary>

```diff
@@ -213,6 +213,32 @@ model SiteWorkActivityStatus {
   employee       String   @db.Char(25)
   employeeEntity Employee @relation(fields: [employee], references: [id])
   stickerNumber  String?  @db.MediumText
+  // Read-only here
+  subcontractorId    String             @db.Char(25)
+  C_presentOnSite    Boolean?
+  attendanceStatuses AttendanceStatus[]
+  attendancesDaily   AttendanceDaily[]
+}
+
+// Read-only here
+model AttendanceDaily {
+  id                           String                 @id @unique(map: "id_UNIQUE") @db.Char(25)
+  site                         String
+  siteEntity                   Site                   @relation(fields: [site], references: [id])
+  siteWorkActivityStatus       String
+  siteWorkActivityStatusEntity SiteWorkActivityStatus @relation(fields: [siteWorkActivityStatus], references: [id])
+  day                          String
+  firstStartTime               String?
+}
+
+// Read-only here
+model AttendanceStatus {
+  id                           String                 @id @unique(map: "id_UNIQUE") @db.Char(25)
+  reportDate                   DateTime
+  siteWorkActivityStatus       String
+  siteWorkActivityStatusEntity SiteWorkActivityStatus @relation(fields: [siteWorkActivityStatus], references: [id])
+  status                       String
+  reportedBySystemReason       String?
 }
 
 // Legacy-owned, read-only.
@@ -535,6 +561,7 @@ model Site {
   siteSettings    String?
   // ISafetyTaskRule[] from shared. Read-only here.
   safetyTaskRules Json?    @db.Json
+  autoAttendance  Boolean?
 
   managerAssignments   ManagerAssignment[]
   permits              Permit[]
@@ -544,6 +571,7 @@ model Site {
   subcontractorToSites SubcontractorToSite[]
   employees            SiteWorkActivityStatus[]
   permitTypeRules      PermitTypeRule[]
+  attendancesDaily     AttendanceDaily[]
 }
 
 model Company {
```

</details>

<details open>
<summary><code>nest-server/common/src/translations/i18n/en/notifications.json</code> · modified · +4 −0</summary>

```diff
@@ -7,6 +7,7 @@
   "LINK_TO_APP_PLACEHOLDER": "Link to BiltOn App",
   "WELCOME_TO_BILTON": "Welcome to BiltOn",
   "PERMIT_STATUS_UPDATED_EMAIL_SUBJECT": "Permit status was updated",
+
   "PUSH_MESSAGE_ADDED_TO_PROJECT": "You were added to {projectName} Project!",
   "PUSH_MESSAGE_TASK_STATUS_CHANGE_TODO": "Task {taskNumber} status was updated to “To Do”",
   "PUSH_MESSAGE_TASK_STATUS_CHANGE_WAITING_FOR_APPROVAL": "Task {taskNumber} status was updated to “Pending Approval”",
@@ -21,10 +22,13 @@
   "PUSH_MESSAGE_WEEKLY_INCOMPLETED_TOOLBOX_REPORT": "A Toolbox Talk is still pending at {siteName}. Tap to review and complete it in the app. \n Una charla de seguridad sigue pendiente en {siteName}. Toca para revisarlo y completarlo en la app. ",
   "PUSH_MESSAGE_WEEKLY_INCOMPLETED_TOOLBOX_REPORT_FOREMAN": "You still need to create this week’s Toolbox Talk for {siteName}. Let’s get it done to stay on track. \n Aún necesitas crear la charla de seguridad de esta semana para {siteName}. Hagámoslo para mantenernos al día.",
   "PUSH_MESSAGE_DAILY_INCOMPLETED_SAFETY_TASK_REPORT_FOREMAN": "{safetyTaskName} is still pending at {siteName}. Tap to review and complete it in the app. \n {safetyTaskName} sigue pendiente en {siteName}. Toca para revisarlo y completarlo en la app.",
+  "PUSH_TITLE_PTP_LATE_ARRIVAL_FOREMAN": "Worker arrived after {safetyTaskName} Meeting",
+  "PUSH_MESSAGE_PTP_LATE_ARRIVAL_FOREMAN": "{employeeName} arrived at {siteName} after a {safetyTaskName} Meeting for {subcontractorName} began. Add them to a {safetyTaskName} or brief them. \n {employeeName} llegó a {siteName} después de que comenzó una reunión de {safetyTaskName} para {subcontractorName}. Agrégalo a un {safetyTaskName} o infórmale.",
   "PUSH_TITLE_PERMIT_EXPIRING_SOON": "Permit {serialNumber} — Expires soon",
   "PUSH_MESSAGE_PERMIT_EXPIRING_SOON": "The {permitTypeName} permit will expire in 30 minutes.",
   "PUSH_TITLE_PERMIT_EXPIRED": "Permit {serialNumber} — Expired",
   "PUSH_MESSAGE_PERMIT_EXPIRED": "The {permitTypeName} permit has reached its end time.",
+
   "SMS_MESSAGE_USER_CREATED": "Hi {fullName}, you were added to BiltOn system! Welcome! You were added as {roleName} at {companyName}. Download app: {linkToDownloadApp} BiltOn. +16467608652. support@bilton.tech",
   "SMS_MESSAGE_USER_ADDED_TO_PROJECT": "Hi {fullName}, you were added to {projectName}, {companyName}. {linkToDownloadApp} BiltOn. +16467608652. support@bilton.tech",
   "SMS_MESSAGE_USER_ADDED_TO_SITE": "Hi {fullName}, you were added to {siteName}, {companyName}. {linkToDownloadApp} BiltOn. +16467608652. support@bilton.tech",
```

</details>

<details open>
<summary><code>nest-server/common/src/translations/i18n/he/notifications.json</code> · modified · +2 −0</summary>

```diff
@@ -18,6 +18,8 @@
   "PUSH_MESSAGE_TASK_RESPONSIBLE_CHANGED_FOR_MONITORING": "התקבלה משימה חדשה למעקב!",
   "PUSH_MESSAGE_TASK_RESPONSIBLE_CHANGED_FOR_REPORTER": "במשימה {taskNumber} בוצע עדכון בשדה אחראי למעקב",
 
+  "PUSH_TITLE_PTP_LATE_ARRIVAL_FOREMAN": "עובד/ת הגיע/ה אחרי ישיבת {safetyTaskName}",
+  "PUSH_MESSAGE_PTP_LATE_ARRIVAL_FOREMAN": "{employeeName} הגיע/ה ל{siteName} אחרי שהתחילה ישיבת {safetyTaskName} של {subcontractorName}. יש להוסיף אותו/ה ל{safetyTaskName} או לתדרך אותו/ה.",
   "PUSH_TITLE_PERMIT_EXPIRING_SOON": "היתר {serialNumber} — עומד לפוג",
   "PUSH_MESSAGE_PERMIT_EXPIRING_SOON": "היתר {permitTypeName} יפוג בעוד 30 דקות.",
   "PUSH_TITLE_PERMIT_EXPIRED": "היתר {serialNumber} — פג תוקף",
```

</details>

<details open>
<summary><code>server-shared/src/attendance/singleTerminalStatus.ts</code> · modified · +1 −0</summary>

```diff
@@ -4,6 +4,7 @@ import { IAttendanceMode } from '../../../shared/src/safety/attendance/attendanc
 import { getMaxSessionWindowHours, WorkerSessionConfig } from './attendanceLogicSettings';
 
 export const AUTO_PRESENT_SYSTEM_REASON = 'auto-present';
+export const ADD_PARTICIPANT_SYSTEM_REASON = 'add-participant';
 
 export interface SingleTerminalStatusInput {
   lastStatus?: string | null;
```

</details>

<details open>
<summary><code>server-shared/src/safety-tasks/ptpLateArrival.spec.ts</code> · added · +37 −0</summary>

```diff
@@ -0,0 +1,37 @@
+import { DbInterface } from '../database/interfaces';
+import { getDefaultSiteSettingsObject, serializeSiteConfiguration } from '../../../shared/src/safety/site/siteConfiguration';
+import { isPtpLateArrivalCandidate } from './ptpLateArrival';
+
+const NOW = Date.parse('2026-11-10T15:00:00Z');
+const RECORDING_ON = serializeSiteConfiguration({ ...getDefaultSiteSettingsObject(), enablePtpMeetingRecording: true });
+const RECORDING_OFF = serializeSiteConfiguration({ ...getDefaultSiteSettingsObject(), enablePtpMeetingRecording: false });
+const CANDIDATE_ROW = { day: '2026-11-10', timezone: 'America/New_York', siteSettings: RECORDING_ON };
+
+const makeDb = (row: unknown) => ({ getFirstRow: jest.fn().mockResolvedValue(row) } as unknown as DbInterface);
+
+describe('isPtpLateArrivalCandidate', () => {
+  beforeEach(() => jest.spyOn(Date, 'now').mockReturnValue(NOW));
+  afterEach(() => jest.restoreAllMocks());
+
+  it('is true for today on a recording site', async () => {
+    const db = makeDb(CANDIDATE_ROW);
+
+    await expect(isPtpLateArrivalCandidate(db, 'daily-1')).resolves.toBe(true);
+    expect(db.getFirstRow).toHaveBeenCalledWith(expect.stringContaining('FROM AttendanceDaily ad'), ['daily-1']);
+  });
+
+  it.each([
+    ['row is missing', undefined],
+    ['day is not today in site timezone', { ...CANDIDATE_ROW, day: '2026-11-09' }],
+    ['recording is disabled', { ...CANDIDATE_ROW, siteSettings: RECORDING_OFF }],
+    ['site settings are empty', { ...CANDIDATE_ROW, siteSettings: null }],
+  ])('is false when %s', async (_, row) => {
+    await expect(isPtpLateArrivalCandidate(makeDb(row), 'daily-1')).resolves.toBe(false);
+  });
+
+  it('uses the site local day near UTC midnight', async () => {
+    jest.spyOn(Date, 'now').mockReturnValue(Date.parse('2026-11-11T02:00:00Z'));
+
+    await expect(isPtpLateArrivalCandidate(makeDb(CANDIDATE_ROW), 'daily-1')).resolves.toBe(true);
+  });
+});
```

</details>

<details open>
<summary><code>server-shared/src/safety-tasks/ptpLateArrival.ts</code> · added · +28 −0</summary>

```diff
@@ -0,0 +1,28 @@
+import { DbInterface } from '../database/interfaces';
+import { deserializeSiteConfiguration } from '../../../shared/src/safety/site/siteConfiguration';
+import { dateOnlyInTimezone } from '../../../shared/src/utils/date-only';
+import { Timezone } from '../../../shared/src/utils/getTimezoneByLocalization';
+
+type AttendanceDailySiteRow = {
+  day: string;
+  timezone: Timezone;
+  siteSettings: string | null;
+};
+
+export const isPtpLateArrivalCandidate = async (db: DbInterface, attendanceDailyId: string): Promise<boolean> => {
+  const row = await db.getFirstRow<AttendanceDailySiteRow | undefined>(
+    `SELECT ad.day, s.timezone, s.siteSettings
+     FROM AttendanceDaily ad
+     INNER JOIN Site s ON s.id = ad.site
+     WHERE ad.id = ?`,
+    [attendanceDailyId]
+  );
+  if (!row) {
+    return false;
+  }
+
+  const isToday = row.day === dateOnlyInTimezone(Date.now(), row.timezone);
+  const isRecordingEnabled = deserializeSiteConfiguration(row.siteSettings).enablePtpMeetingRecording === true;
+
+  return isToday && isRecordingEnabled;
+};
```

</details>

<details open>
<summary><code>server/src/db-watchers/config.ts</code> · modified · +6 −0</summary>

```diff
@@ -1,5 +1,6 @@
 import { DbWatcherRule } from '../../../server-shared/src/db-watcher/types';
 import { counterProcessor } from './processors/counterProcessor';
+import { ptpLateArrivalProcessor } from './processors/ptpLateArrivalProcessor';
 import { subcontractorsSearchable } from './processors/subcontractorsSearchable';
 
 /**
@@ -48,4 +49,9 @@ export const dbWatcherConfig: DbWatcherRule[] = [
     ],
     processors: [counterProcessor],
   },
+  {
+    tableName: 'AttendanceDaily',
+    fields: ['firstStartTime'],
+    processors: [ptpLateArrivalProcessor],
+  },
 ];
```

</details>

<details open>
<summary><code>server/src/db-watchers/processors/ptpLateArrivalProcessor.spec.ts</code> · added · +48 −0</summary>

```diff
@@ -0,0 +1,48 @@
+jest.mock('../../tasks-queue/emitters', () => ({
+  enqueueSafetyTasksTask: jest.fn().mockResolvedValue({ id: 'job-1' }),
+}));
+
+jest.mock('../../utils/mysql', () => ({
+  Db: jest.fn(),
+}));
+
+jest.mock('../../../../server-shared/src/safety-tasks/ptpLateArrival', () => ({
+  isPtpLateArrivalCandidate: jest.fn(),
+}));
+
+import { enqueueSafetyTasksTask } from '../../tasks-queue/emitters';
+import { Db } from '../../utils/mysql';
+import { isPtpLateArrivalCandidate } from '../../../../server-shared/src/safety-tasks/ptpLateArrival';
+import { ptpLateArrivalProcessor } from './ptpLateArrivalProcessor';
+
+const FIRST_ARRIVAL = { firstStartTime: { old: null, new: '08:12' } };
+
+describe('ptpLateArrivalProcessor', () => {
+  beforeEach(() => jest.mocked(isPtpLateArrivalCandidate).mockResolvedValue(true));
+  afterEach(() => jest.clearAllMocks());
+
+  it.each(['INSERT', 'UPDATE'] as const)('%s: enqueues the check on first arrival of a candidate', async operation => {
+    await ptpLateArrivalProcessor('daily-1', FIRST_ARRIVAL, operation);
+
+    expect(isPtpLateArrivalCandidate).toHaveBeenCalledWith(expect.any(Db), 'daily-1');
+    expect(enqueueSafetyTasksTask).toHaveBeenCalledWith('NOTIFY_PTP_LATE_ARRIVAL', { attendanceDailyId: 'daily-1' });
+  });
+
+  it.each([
+    ['firstStartTime moves earlier', { old: '08:12', new: '07:55' }],
+    ['firstStartTime stays null', { old: null, new: null }],
+  ])('does not check or enqueue when %s', async (_, firstStartTime) => {
+    await ptpLateArrivalProcessor('daily-1', { firstStartTime }, 'UPDATE');
+
+    expect(isPtpLateArrivalCandidate).not.toHaveBeenCalled();
+    expect(enqueueSafetyTasksTask).not.toHaveBeenCalled();
+  });
+
+  it('does not enqueue when the row is not a candidate', async () => {
+    jest.mocked(isPtpLateArrivalCandidate).mockResolvedValue(false);
+
+    await ptpLateArrivalProcessor('daily-1', FIRST_ARRIVAL, 'INSERT');
+
+    expect(enqueueSafetyTasksTask).not.toHaveBeenCalled();
+  });
+});
```

</details>

<details open>
<summary><code>server/src/db-watchers/processors/ptpLateArrivalProcessor.ts</code> · added · +19 −0</summary>

```diff
@@ -0,0 +1,19 @@
+import { TriggerProcessor } from '../../../../server-shared/src/db-watcher/types';
+import { enqueueSafetyTasksTask } from '../../tasks-queue/emitters';
+import { NOTIFY_PTP_LATE_ARRIVAL } from '../../../../nest-server/apps/safety-tasks/contracts/queue';
+import { getLogger } from '../../../../shared/src/logging/logging';
+import { Db } from '../../utils/mysql';
+import { isPtpLateArrivalCandidate } from '../../../../server-shared/src/safety-tasks/ptpLateArrival';
+
+export const ptpLateArrivalProcessor: TriggerProcessor = async (recordId, changedData) => {
+  const firstStartTime = changedData.firstStartTime;
+  const isFirstArrivalOfDay = firstStartTime?.old === null && firstStartTime.new !== null;
+  if (!isFirstArrivalOfDay) return;
+
+  // Quick filter the most of the cases when we don't need to trigger the job
+  const shouldEnqueue = await isPtpLateArrivalCandidate(new Db(), recordId);
+  if (!shouldEnqueue) return;
+
+  const { id: jobId } = await enqueueSafetyTasksTask(NOTIFY_PTP_LATE_ARRIVAL, { attendanceDailyId: recordId });
+  getLogger().log('[db-watcher] enqueued PTP late arrival check', { recordId, jobId });
+};
```

</details>

<details open>
<summary><code>server/src/graphql/resolvers/employee/updateEmployeeSiteAttendanceStatus.ts</code> · modified · +10 −1</summary>

```diff
@@ -18,8 +18,15 @@ import {
 import { TaskSequence } from '../../../../../server-shared/src/tasks-queue/sequence/interface';
 import { recalculateSiteEmployeeWithRetry } from './recalculateSiteEmployeeFields';
 
-export const updateEmployeeSiteAttendanceStatus = async (_, vars: MutationUpdateEmployeeSiteAttendanceStatusArgs, ctx: Context, info) => {
+export const updateEmployeeSiteAttendanceStatus = async (
+  _,
+  vars: MutationUpdateEmployeeSiteAttendanceStatusArgs,
+  ctx: Context,
+  info,
+  internalParams?: { systemReason?: string }
+) => {
   const { data } = vars;
+  const reportedBySystemReason = internalParams?.systemReason;
   let { employeeId, siteId, status, reportDate, comments } = data;
 
   const prisma = getPrisma();
@@ -65,6 +72,7 @@ export const updateEmployeeSiteAttendanceStatus = async (_, vars: MutationUpdate
                   reportDate,
                   status,
                   reportedBy: { connect: { id: getIdentityData().userId } },
+                  reportedBySystemReason,
                   subcontractorId: subcontractorId,
                 },
               },
@@ -86,6 +94,7 @@ export const updateEmployeeSiteAttendanceStatus = async (_, vars: MutationUpdate
             reportDate,
             status,
             reportedBy: { connect: { id: getIdentityData().userId } },
+            reportedBySystemReason,
             subcontractorId: subcontractorId,
           },
         },
```

</details>

<details open>
<summary><code>server/src/modules/safety-tasks/participantsAdded.ts</code> · modified · +4 −1</summary>

```diff
@@ -9,6 +9,7 @@ import { activateSiteWorkActivityStatuses } from '../../graphql/resolvers/employ
 import { updateEmployeeSiteAttendanceStatus } from '../../graphql/resolvers/employee/updateEmployeeSiteAttendanceStatus';
 import { sendSafetyTaskUploadedNotificationToRecentlyArrivedWorkers } from '../notifications/newWorkerArrivedToSiteNotifyAboutSafetyTask/newWorkerArrivedToSiteNotifyAboutSafetyTask';
 import { getPrisma } from '../../utils/prisma-cli';
+import { ADD_PARTICIPANT_SYSTEM_REASON } from '../../../../server-shared/src/attendance/singleTerminalStatus';
 import { Context } from '../../types';
 
 const activateInactiveEmployeesOnSite = async (employeeIds: string[], siteId: string) => {
@@ -47,7 +48,9 @@ export const applySafetyTaskParticipantsAdded = async (payload: SafetyTaskPartic
 
   if (shouldRoutineParticipantChangeUpdateSitePresence(type, safetyTaskRules)) {
     await BBPromise.map(employeeIds, employeeId =>
-      updateEmployeeSiteAttendanceStatus(undefined, { data: { employeeId, siteId, status: AttendanceStatusOptions.Present } }, ctx, info)
+      updateEmployeeSiteAttendanceStatus(undefined, { data: { employeeId, siteId, status: AttendanceStatusOptions.Present } }, ctx, info, {
+        systemReason: ADD_PARTICIPANT_SYSTEM_REASON,
+      })
     );
   }
 
```

</details>

<details open>
<summary><code>server/src/utils/worklog-attendance-statuses.ts</code> · modified · +1 −1</summary>

```diff
@@ -61,7 +61,7 @@ export const fetchAttendanceStatusesExtended = async (
       and reportDate < ?
       and s.id = ?
       and attStat.reportedByDevice is null
-      and (attStat.reportedBySystemReason = 'employee' or attStat.reportedBySystemReason = 'manual' or attStat.reportedBySystemReason is NULL);  -- 'manual' is where manager manually set entry or exit time. NULL (with NULL is reportedByDevice) is when manager manually flipped the switch of attendance.
+      and (attStat.reportedBySystemReason = 'employee' or attStat.reportedBySystemReason = 'manual' or attStat.reportedBySystemReason = 'add-participant' or attStat.reportedBySystemReason is NULL);  -- 'manual' is where manager manually set entry or exit time. NULL (with NULL is reportedByDevice) is when manager manually flipped the switch of attendance.
       `,
       [startDateTimestamp(startDate), endDateTimestamp(endDate), siteId]
     )) as [AttendanceStatusExtended[], any];
```

</details>

<details open>
<summary><code>shared/src/general/push-notifications-data.types.ts</code> · modified · +8 −0</summary>

```diff
@@ -60,6 +60,13 @@ type DailyIncompletedPTPReportNotificationParameters = {
   openScreen: typeof PushNotificationLandingScreen.PTP;
 };
 
+type PtpLateArrivalNotificationParameters = {
+  siteId: string;
+  quickFilterValue?: PTPQuickFilter;
+  analyticsNotificationType?: string;
+  openScreen: typeof PushNotificationLandingScreen.PTP;
+};
+
 type DailyIncompletedJHAReportNotificationParameters = {
   siteId: string;
   quickFilterValue?: JHAQuickFilter;
@@ -99,6 +106,7 @@ export type PushNotificationParameters =
   | DailyIncompletedPreshiftReportNotificationParameters
   | DailyIncompletedToolboxTalkReportNotificationParameters
   | DailyIncompletedPTPReportNotificationParameters
+  | PtpLateArrivalNotificationParameters
   | DailyIncompletedJHAReportNotificationParameters
   | SafetyIssueNotificationParameters
   | SafetyTaskParticipantsNotificationParameters
```

</details>
