## JobSearch.tsx

```tsx
  const visibleJobs = useMemo(() => {
    const normalizedSearch = appliedSearch.trim().toLowerCase();
    const minSalary = selectedMinSalary === "Any salary" ? 0 : Number(selectedMinSalary.replace(/\D/g, "")) || 0;

    const filtered = jobs.filter((job) => {
      const jId = Number(job.id);
      if (
        appliedJobIds.some((id) => Number(id) === jId) ||
        Boolean(applicationStatusByJobId[jId]) ||
        Boolean(applicationStatusByJobId[String(jId) as any])
      ) {
        return false;
      }

      const combined = `${job.title} ${job.company} ${job.location} ${job.summary} ${job.badges.join(" ")} ${job.skillTags.join(" ")} ${job.qualTags.join(" ")}`.toLowerCase();

      const bySearch =
        !normalizedSearch ||
        matchesJobWithTaxonomy(
          {
            title: job.title,
            description: `${job.summary} ${job.responsibilities}`,
            qualifications: job.qualifications,
            required_skills: [job.skillTags.join(", "), job.badges.join(", ")].join(", "),
            badges: job.badges,
          },
          normalizedSearch
        ) ||
        combined.includes(normalizedSearch);

      const byWorkArrangement = (() => {
        if (selectedWorkArrangement === "Any arrangement") return true;
        const targetWa = selectedWorkArrangement.replace(/[^a-zA-Z]/g, "").toLowerCase();
        const jobWa = (job.setup || "").toLowerCase();
        if (targetWa === "remote") {
          return jobWa.includes("remote") || jobWa.includes("hybrid");
        } else if (targetWa === "onsite") {
          return jobWa.includes("site") || jobWa.includes("hybrid");
        } else if (targetWa === "hybrid") {
          return jobWa.includes("hybrid");
        }
        return jobWa === targetWa;
      })();

      const bySalary = minSalary === 0 || job.salaryMin >= minSalary;

      const bySkills =
        filterSkills.length === 0 ||
        filterSkills.some((fs) => {
          const sName = fs.name;
          const sLower = sName.toLowerCase();
          return (
            job.skillTags.some((st) => isSkillMatch(sName, st) || st.toLowerCase().includes(sLower) || sLower.includes(st.toLowerCase())) ||
            job.badges.some((b) => isSkillMatch(sName, b) || b.toLowerCase().includes(sLower) || sLower.includes(b.toLowerCase())) ||
            isSkillMatch(sName, job.summary) ||
            isSkillMatch(sName, job.qualifications) ||
            isSkillMatch(sName, job.responsibilities)
          );
        });

      const byQualifications =
        filterQualifications.length === 0 ||
        filterQualifications.some((fq) => {
          const qName = fq.name;
          const qLower = qName.toLowerCase();
          return (
            job.qualTags.some((qt) => isSkillMatch(qName, qt) || qt.toLowerCase().includes(qLower) || qLower.includes(qt.toLowerCase())) ||
            isSkillMatch(qName, job.qualifications) ||
            isSkillMatch(qName, job.summary)
          );
        });

      const byCertifications =
        filterCertifications.length === 0 ||
        filterCertifications.some((fc) => {
          const cName = fc.name;
          const cLower = cName.toLowerCase();
          return (
            job.certTags.some((ct) => isSkillMatch(cName, ct) || ct.toLowerCase().includes(cLower) || cLower.includes(ct.toLowerCase())) ||
            job.qualTags.some((qt) => isSkillMatch(cName, qt) || qt.toLowerCase().includes(cLower) || cLower.includes(qt.toLowerCase())) ||
            isSkillMatch(cName, job.certifications || "")
          );
        });

      return (
        bySearch &&
        byKeyword &&
        byRole &&
        byProvince &&
        byCity &&
        byWorkArrangement &&
        bySalary &&
        bySkills &&
        byQualifications &&
        byCertifications
      );
    });

    const scope = sortBy === "Bookmarked" ? filtered.filter((job) => bookmarkedIds.includes(job.id)) : filtered;

    const sorted = [...scope].sort((a, b) => {
      if (sortBy === "Match") {
        return calculateJobMatch(b, applicantMatchProfile) - calculateJobMatch(a, applicantMatchProfile);
      }

      const aTime = a.createdAt ? Date.parse(a.createdAt) : NaN;
      const bTime = b.createdAt ? Date.parse(b.createdAt) : NaN;
      if (!Number.isNaN(aTime) && !Number.isNaN(bTime) && aTime !== bTime) {
        return bTime - aTime;
      }
      return a.createdRank - b.createdRank;
    });

    return sorted;
  }, [
    jobs,
    appliedSearch,
    selectedRole,
    selectedProvince,
    selectedCity,
    selectedWorkArrangement,
    selectedMinSalary,
    selectedKeyword,
    filterSkills,
    filterQualifications,
    filterCertifications,
    sortBy,
    bookmarkedIds,
    appliedJobIds,
    applicationStatusByJobId,
    applicantMatchProfile,
  ]);

  const applyToJob = async (jobId: number) => {
    if (!applicantUserId) {
      setJobsMessage("Sign in as applicant to apply for jobs.");
      return;
    }
    if (appliedJobIds.includes(jobId)) return;

    setApplyingJobId(jobId);
    setJobsMessage("");
    try {
      const response = await authFetch(`/api/applicants/${applicantUserId}/applications`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ job_post_id: jobId }),
      });
      const data = await response.json();
      if (!response.ok) throw new Error(data?.message || "Unable to submit application.");
      setAppliedJobIds((current) => (current.includes(jobId) ? current : [...current, jobId]));
      setApplicationStatusByJobId((prev) => ({ ...prev, [jobId]: "submitted" }));
      setJobsMessage("Application submitted successfully! You can track this application in My Applications on your Dashboard.");
    } catch (error) {
      setJobsMessage(error instanceof Error ? error.message : "Unable to submit application.");
    } finally {
      setApplyingJobId(null);
    }
  };
```

## ApplicantProfile.tsx

```tsx
  const completionChecks = useMemo(() => {
    const p = draft;
    const hasTargetRole =
      (targetRoles && targetRoles.length > 0 && targetRoles.some((r) => r.title && String(r.title).trim())) ||
      Boolean(p.desired_job_title && String(p.desired_job_title).trim()) ||
      (() => {
        if (!p.target_roles_json) return false;
        try {
          const arr = JSON.parse(p.target_roles_json);
          return Array.isArray(arr) && arr.length > 0 && arr.some((r: any) => r.title && String(r.title).trim());
        } catch {
          return false;
        }
      })();
    const hasEducation = Boolean(p.qualifications && String(p.qualifications).trim());
    const hasSkills = Boolean(p.skills && String(p.skills).trim());

    const allChecks = [hasTargetRole, hasEducation, hasSkills];
    const done = allChecks.filter(Boolean).length;
    const percent = Math.round((done / allChecks.length) * 100);
    const colorBand = percent <= 50 ? "red" : percent <= 80 ? "yellow" : "green";

    return {
      hasTargetRole,
      hasEducation,
      hasSkills,
      percent,
      colorBand,
    };
  }, [profile, draft, targetRoles]);

  const processResumeUpload = async (file: File) => {
    if (!userId || isUploadingResume) return;

    const ext = file.name.split(".").pop()?.toLowerCase();
    if (!ext || !["pdf", "doc", "docx"].includes(ext)) {
      setProfileMessage("Please select a valid document (.pdf, .doc, .docx).");
      return;
    }

    if (file.size > 10 * 1024 * 1024) {
      setProfileMessage("File size exceeds maximum limit of 10 MB.");
      return;
    }

    setIsUploadingResume(true);
    setProfileMessage("");

    try {
      const formData = new FormData();
      formData.append("resume", file);

      const response = await fetch(`/api/applicants/${userId}/resume`, {
        method: "POST",
        body: formData,
      });

      let data: any = {};
      try {
        data = await response.json();
      } catch {}

      if (!response.ok) {
        throw new Error(data.message || "Failed to upload resume.");
      }

      setProfileMessage("Resume uploaded and stored in database.");
      await fetchProfile(userId);
    } catch (error) {
      setProfileMessage(error instanceof Error ? error.message : "Unable to upload resume.");
    } finally {
      setIsUploadingResume(false);
    }
  };
```

## Applicant-Dashboard.tsx

```tsx
  const sortedSmartMatches = useMemo(() => {
    const unappliedJobs = jobs.filter((job) => !appliedJobIds.includes(job.id) && job.status === "open");
    const scoredJobs = unappliedJobs.map((job) => ({
      job,
      score: calculateJobMatch(job, applicantMatchProfile),
    }));

    // 1. High confidence recommendation (score >= 50%)
    const recommended = scoredJobs.filter(({ score }) => score >= 50);
    if (recommended.length > 0) {
      return recommended.sort((a, b) => b.score - a.score).map(({ job }) => job);
    }

    // 2. Partial / good fit matches (score > 0%)
    const partialMatches = scoredJobs.filter(({ score }) => score > 0);
    if (partialMatches.length > 0) {
      return partialMatches.sort((a, b) => b.score - a.score).map(({ job }) => job);
    }

    // 3. Fallback: Return open unapplied jobs so smart matches section is never an empty dead end
    return unappliedJobs.slice(0, 10);
  }, [jobs, appliedJobIds, applicantMatchProfile]);
```

## Employer-JobPosts.tsx

```tsx
  const publishJob = async () => {
    const effectiveTitle = form.title.trim();

    setIsPublishing(true);
    setProfileMessage("");
    try {
      const response = await fetch(
        isEditMode ? `/api/employers/${employerId}/job-posts/${editingJobId}` : `/api/employers/${employerId}/job-posts`,
        {
          method: isEditMode ? "PUT" : "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({
            title: effectiveTitle,
            location: selectedLocations.length > 0 ? Array.from(new Set(selectedLocations.map(cleanBranchLocation))).join(", ") : cleanBranchLocation(form.location),
            locations: selectedLocations,
            application_limit: form.application_limit,
            work_arrangement: form.work_arrangement,
            experience_level: form.experience_level || null,
            close_date: form.close_date,
            is_urgent: form.is_urgent,
            hide_salary: form.hide_salary ? 1 : 0,
            salary_min: toSalaryPayload(form.salary_min),
            salary_max: toSalaryPayload(form.salary_max),
            description: form.description,
            qualifications: JSON.stringify(selectedQualifications),
            certifications: JSON.stringify(selectedCertifications),
            required_skills: JSON.stringify(selectedSkills),
          }),
        }
      );
      const data = await response.json();
      if (!response.ok) throw new Error(data?.message || (isEditMode ? "Unable to update job." : "Unable to publish job."));
      setProfileMessage(isEditMode ? "Job post updated successfully." : `Job post published successfully.`);
      window.location.href = `/employer-job-posts?refreshed=${Date.now()}`;
    } catch (error) {
      setProfileMessage(error instanceof Error ? error.message : (isEditMode ? "Unable to update job." : "Unable to publish job."));
    } finally {
      setIsPublishing(false);
    }
  };
```

## Employer-ApplicantManagement.tsx

```tsx
function getMatchPercent(app: Application, profileOverride?: any, jobsMap?: Record<number, any>): number {
  if ((app as any).match_percent && typeof (app as any).match_percent === "number") {
    return (app as any).match_percent;
  }
  const candSource = profileOverride || app;
  const jobSource = (jobsMap && app.job_post_id ? jobsMap[app.job_post_id] : null) || {};

  return calculateCandidateMatch(
    {
      desired_job_title: candSource.desired_job_title || app.desired_job_title || "",
      work_arrangement: candSource.work_arrangement || app.work_arrangement || "",
      expected_salary: candSource.expected_salary || app.expected_salary || 0,
      skills: candSource.skills || app.skills || "",
      qualifications: candSource.qualifications || app.qualifications || "",
      certifications: candSource.certifications || app.certifications || "",
      city: candSource.city || app.city || "",
      preferred_locations: candSource.preferred_locations || app.preferred_locations || "",
    },
    {
      title: jobSource.title || app.job_title || "",
      work_arrangement: jobSource.work_arrangement || app.job_work_arrangement || "",
      required_skills: jobSource.required_skills || jobSource.skills || app.job_required_skills || "",
      skills: jobSource.skills || jobSource.required_skills || app.job_required_skills || "",
      required_qualifications: jobSource.qualifications || jobSource.required_qualifications || app.job_required_qualifications || "",
      qualifications: jobSource.qualifications || jobSource.required_qualifications || app.job_required_qualifications || "",
      required_certifications: jobSource.certifications || jobSource.required_certifications || app.job_required_certifications || "",
      certifications: jobSource.certifications || jobSource.required_certifications || app.job_required_certifications || "",
      skillTags: jobSource.skillTags,
      qualTags: jobSource.qualTags,
      certTags: jobSource.certTags,
      location: jobSource.location || app.job_location || "",
      salary_min: Number(jobSource.salary_min) || Number(app.job_salary_min) || 0,
      salary_max: Number(jobSource.salary_max) || Number(app.job_salary_max) || 0,
    }
  );
}

  const filteredApplications = useMemo(() => {
    const list = applications.filter((app) => {
      if (isDeniedStatus(app.status)) {
        return false;
      }

      // 1. Search Query
      if (appliedSearchQuery) {
        const q = appliedSearchQuery.toLowerCase();
        const name = (app.applicant_name || "").toLowerCase();
        const title = (app.job_title || "").toLowerCase();
        const desired = (app.desired_job_title || "").toLowerCase();
        const city = (app.city || "").toLowerCase();
        const skills = (app.skills || "").toLowerCase();
        const quals = (app.qualifications || "").toLowerCase();
        if (
          !name.includes(q) &&
          !title.includes(q) &&
          !desired.includes(q) &&
          !city.includes(q) &&
          !skills.includes(q) &&
          !quals.includes(q)
        ) {
          return false;
        }
      }

      // 2. Job Post Pool
      if (jobFilter !== "all") {
        const matchesJob = app.job_post_id
          ? String(app.job_post_id) === String(jobFilter)
          : (app.job_title || "").toLowerCase() === jobFilter.toLowerCase();
        if (!matchesJob) {
          return false;
        }
      }

      // 3. Location, Work Arrangement, Experience & Salary Range filtering
      if (selectedCity !== "All Cities") {
        const cityClean = selectedCity.toLowerCase().replace(", cavite", "").trim();
        const appCity = (app.city || "").toLowerCase();
        const appAddr = (app.address || "").toLowerCase();
        if (!appCity.includes(cityClean) && !appAddr.includes(cityClean)) return false;
      }

      if (arrangementFilter !== "all") {
        const appSetup = (app.work_arrangement || "").toLowerCase();
        const jobSetup = (app.job_work_arrangement || "").toLowerCase();
        const targetSetup = arrangementFilter.toLowerCase();
        const isFlexible = appSetup.includes("any") || appSetup.includes("flexible") || appSetup === "";
        if (!isFlexible && !appSetup.includes(targetSetup) && !jobSetup.includes(targetSetup)) return false;
      }

      return true;
    });
    return list;
  }, [
    applications,
    allJobsMap,
    appliedSearchQuery,
    jobFilter,
    selectedProvince,
    selectedCity,
    arrangementFilter,
    selectedExperience,
    selectedMinSalary,
    selectedMaxSalary,
    salaryError,
    filterSkills,
  ]);

  const handleConfirmDecision = async () => {
    if (decisionModalApps.length === 0 || !decisionModalAction) return;

    if (isSchedulingImmediate && decisionModalAction === "approved") {
      if (!schedDate || !schedDate.trim()) {
        setWarningPopup("Please select a date for the interview.");
        return;
      }
      if (!schedStartTime || !schedStartTime.trim()) {
        setWarningPopup("Please select a start time for the interview.");
        return;
      }
    }

    setIsDecisionSubmitting(true);

    try {
      const results = await Promise.all(
        decisionModalApps.map(async (app) => {
          let finalMessageText = "";
          if (decisionMessageType === "automated") {
            finalMessageText = buildDecisionNotice(
              decisionModalAction,
              app.applicant_name,
              app.job_title || "Job Position",
              companyLabel || "Employer",
              customDecisionTemplates,
              isSchedulingImmediate,
              isSchedulingImmediate
                ? {
                    date: schedDate,
                    startTime: schedStartTime,
                    endTime: schedEndTime,
                    type: schedType,
                    stage: schedStage,
                    location: schedLocation.trim() || (schedType === "Virtual" ? "Online Meeting (link will be provided)" : (companyLabel ? (companyLabel + " Main Office") : "Company Office")),
                    notes: schedNotes,
                  }
                : undefined
            );
          } else {
            finalMessageText = manualMessageText.trim();
          }

          const res = await fetch(`/api/applications/${app.id}/status`, {
            method: "PUT",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({
              status: decisionModalAction,
              message_type: decisionMessageType,
              message_text: finalMessageText,
              skip_interview: decisionModalAction === "approved",
            }),
          });
          const data = await res.json().catch(() => ({}));
          return { ok: res.ok, appId: app.id, app, data };
        })
      );
    } finally {
      setIsDecisionSubmitting(false);
    }
  };
```

## Employer-ApplicantFinder.tsx

```tsx
  const filteredCandidates = useMemo(() => {
    const targetJob = selectedJobId ? activeJobs.find((j) => j.id === selectedJobId) || null : null;

    const list = candidates.filter((cand) => {
      if (searchMode === "nearby") {
        const isNearbyDiscoveryActive = Boolean(
          cand.nearby_location && cand.nearby_location.trim().length > 0
        );
        if (!isNearbyDiscoveryActive) {
          return false;
        }
      }

      if (targetJob) {
        const targetTitle = (targetJob.title || "").toLowerCase();
        const candRole = (cand.desired_job_title || "").toLowerCase();
        const candTargetRoles = getCandidateTargetRoles(cand).map((r) => r.toLowerCase());
        const candSummary = (cand.summary || "").toLowerCase();
        const candWorkExp = (cand.work_experience_json || "").toLowerCase();
        const candSkills = (cand.skills || "").toLowerCase();

        const roleMatches =
          candTargetRoles.some((r) => r.includes(targetTitle) || targetTitle.includes(r)) ||
          (candRole && (candRole.includes(targetTitle) || targetTitle.includes(candRole))) ||
          candSummary.includes(targetTitle) ||
          candWorkExp.includes(targetTitle);

        const jobSkills = parseItemList(targetJob.required_skills || targetJob.skills || "", []);
        const candSkillsList = parseItemList(cand.skills, []);
        const skillsOverlap = jobSkills.length > 0 && jobSkills.some((js) => {
          const jsLower = js.toLowerCase();
          return candSkills.includes(jsLower) || candSkillsList.some((cs) => isSkillMatch(cs, js));
        });

        const candMatchScore = calculateCandidateMatch(
          {
            desired_job_title: cand.desired_job_title || "",
            work_arrangement: cand.work_arrangement || "",
            expected_salary: cand.expected_salary || 0,
            skills: cand.skills || "",
            qualifications: cand.qualifications || "",
            certifications: cand.certifications || "",
            city: cand.city || cand.address || "",
            preferred_locations: cand.preferred_locations || "",
          },
          targetJob
        );

        if (!roleMatches && !skillsOverlap && candMatchScore < 40) {
          return false;
        }
      }

      if (filterLocations.length > 0) {
        const matchesLoc = filterLocations.some((locTag) => candidateMatchesLocationTag(cand, locTag));
        if (!matchesLoc) return false;
      }

      return true;
    });

    if (sortBy === "Best Match" && searchMode === "manual") {
      return [...list].sort((a, b) => {
        if (targetJob) {
          const matchA = calculateCandidateMatch(
            {
              desired_job_title: a.desired_job_title || "",
              work_arrangement: a.work_arrangement || "",
              expected_salary: a.expected_salary || 0,
              skills: a.skills || "",
              qualifications: a.qualifications || "",
              certifications: a.certifications || "",
              city: a.city || a.address || "",
              preferred_locations: a.preferred_locations || "",
            },
            targetJob
          );
          const matchB = calculateCandidateMatch(
            {
              desired_job_title: b.desired_job_title || "",
              work_arrangement: b.work_arrangement || "",
              expected_salary: b.expected_salary || 0,
              skills: b.skills || "",
              qualifications: b.qualifications || "",
              certifications: b.certifications || "",
              city: b.city || b.address || "",
              preferred_locations: b.preferred_locations || "",
            },
            targetJob
          );
          if (matchB !== matchA) return matchB - matchA;
        }
        return Number(b.rating || 0) - Number(a.rating || 0);
      });
    }
    return list;
  }, [
    candidates,
    appliedSearchQuery,
    searchMode,
    filterLocations,
    selectedGeoProvince,
    selectedGeoCity,
    selectedGeoScope,
    selectedJobId,
    activeJobs,
    selectedRole,
    selectedLocation,
    selectedArrangement,
    selectedExperience,
    selectedMinSalary,
    filterSkills,
    filterQualifications,
    filterCertifications,
    sortBy,
  ]);
```

## Employer-NoticesFaqs.tsx

```tsx
  const addFaq = async () => {
    if (!userId || isAddingFaq) return;
    if (!newFaq.question.trim() || !newFaq.answer.trim()) {
      setPageMessage("Question and answer are required.");
      return;
    }
    setIsAddingFaq(true);
    setPageMessage("");
    try {
      const response = await fetch(`/api/employers/${userId}/faqs`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          question: newFaq.question.trim(),
          answer: newFaq.answer.trim(),
          question_type: newFaq.question_type,
          is_active: true,
        }),
      });
      const data = await response.json();
      if (!response.ok) throw new Error(data?.message || "Unable to create FAQ.");
      setFaqs((current) => [data.faq, ...current]);
      setNewFaq({ question: "", answer: "", question_type: "Requirements", is_active: true });
    } catch (error) {
      setPageMessage(error instanceof Error ? error.message : "Unable to create FAQ.");
    } finally {
      setIsAddingFaq(false);
    }
  };
```

## Admin-ApplicantAnalytics.tsx

```tsx
    const fetchAnalytics = async () => {
      try {
        setIsLoading(true);
        const res = await authFetch("/api/admin/applicant-analytics");
        if (res.ok) {
          const data = await res.json();
          setAnalytics(data);
        } else {
          setAnalytics(emptyAnalytics);
        }
      } catch {
        setAnalytics(emptyAnalytics);
      } finally {
        setIsLoading(false);
      }
    };
```

```tsx
          <div className="analytics-grid">
            <div className="graph-card">
              <div className="graph-card-header">
                <h3>Applicant Location Distribution (Cavite)</h3>
                <span className="graph-badge">Geographic</span>
              </div>
              <div className="bar-chart-vertical">
                {analytics.cityDistribution.map((item) => (
                  <div key={item.city} className="bar-vertical-item">
                    <div className="bar-vertical-track">
                      <div
                        className="bar-vertical-fill"
                        style={{ height: `${Math.max(item.percentage, 8)}%`, backgroundColor: item.color }}
                      />
                    </div>
                    <strong className="bar-val">{item.count}</strong>
                    <span className="bar-lbl">{item.city}</span>
                  </div>
                ))}
              </div>
            </div>

            <div className="graph-card">
              <div className="graph-card-header">
                <h3>Top Competencies & Skill Inventory</h3>
                <span className="graph-badge">Skills</span>
              </div>
              <div className="horizontal-bar-list">
                {analytics.skillsSupply.map((item) => (
                  <div key={item.skill} className="hbar-row">
                    <div className="hbar-label-row">
                      <span>{item.skill}</span>
                      <strong>{item.candidates} candidate{item.candidates !== 1 ? "s" : ""}</strong>
                    </div>
                    <div className="hbar-track">
                      <div className="hbar-fill" style={{ width: `${Math.max(item.level, 8)}%` }} />
                    </div>
                  </div>
                ))}
              </div>
            </div>

            <div className="graph-card">
              <div className="graph-card-header">
                <h3>Application Pipeline & Conversion Funnel</h3>
                <span className="graph-badge">Recruitment Funnel</span>
              </div>
              <div className="funnel-container">
                {analytics.applicationPipeline.map((stage) => (
                  <div key={stage.stage} className="funnel-row">
                    <div className="funnel-meta">
                      <span className="funnel-name">{stage.stage}</span>
                      <strong className="funnel-count">{stage.count} ({stage.conversion})</strong>
                    </div>
                    <div className="funnel-track">
                      <div
                        className="funnel-fill"
                        style={{
                          width: `${maxPipelineCount > 0 ? (stage.count / maxPipelineCount) * 100 : 0}%`,
                          backgroundColor: stage.color,
                        }}
                      />
                    </div>
                  </div>
                ))}
              </div>
            </div>
          </div>
```

## Admin-EmployerAnalytics.tsx

```tsx
    const fetchAnalytics = async () => {
      try {
        setIsLoading(true);
        const res = await authFetch("/api/admin/employer-analytics");
        if (res.ok) {
          const data = await res.json();
          setAnalytics(data);
        } else {
          setAnalytics(emptyAnalytics);
        }
      } catch {
        setAnalytics(emptyAnalytics);
      } finally {
        setIsLoading(false);
      }
    };
```

```tsx
            <div className="emp-graph-card">
              <div className="emp-graph-header">
                <h3>Job Openings by Municipal Hub</h3>
                <span className="emp-graph-badge">Regional Demand</span>
              </div>
              <div className="emp-hbar-list">
                {analytics.jobLocations.map((item) => (
                  <div key={item.city} className="emp-hbar-row">
                    <div className="emp-hbar-meta">
                      <span>{item.city}</span>
                      <strong>{item.openJobs} active listing{item.openJobs !== 1 ? "s" : ""}</strong>
                    </div>
                    <div className="emp-hbar-track">
                      <div className="emp-hbar-fill" style={{ width: `${Math.max(item.percentage ?? item.fillRate, 8)}%` }} />
                    </div>
                  </div>
                ))}
              </div>
            </div>

            <div className="emp-graph-card">
              <div className="emp-graph-header">
                <h3>Job Post Status & Priority Ratio</h3>
                <span className="emp-graph-badge">Posting Velocity</span>
              </div>
              <div className="status-ratio-container">
                {analytics.postingStatus.map((st) => (
                  <div key={st.label} className="status-ratio-box" style={{ borderLeftColor: st.color }}>
                    <div className="status-ratio-details">
                      <span className="status-ratio-lbl">{st.label}</span>
                      <strong className="status-ratio-val">
                        {st.count} Listing{st.count !== 1 ? "s" : ""} ({st.percentage}%)
                      </strong>
                    </div>
                    <div className="status-progress-track">
                      <div
                        className="status-progress-fill"
                        style={{ width: `${Math.max(st.percentage, 5)}%`, backgroundColor: st.color }}
                      />
                    </div>
                  </div>
                ))}
              </div>
            </div>
```
